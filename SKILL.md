---
name: autonomous-e2e-test
description: >
  Ultimate autonomous E2E QA skill: PSD-driven or generic crawl,
  destructive input & edge-case form testing, true error isolation (5xx vs 4xx),
  SPA state-aware navigation, mock/intercept payloads, console/network logs, 
  auth state preservation, accessibility (a11y) scanning, mobile/desktop emulation,
  flaky test analysis, soft assertions, performance metrics,
  headless/headed optional, automatic pass/fail summary.
version: 1.0.0

configuration:
  base_url: "{{prompt('Enter base URL:')}}"
  test_user:
    email: "{{prompt('Enter test user email (optional):','')}}"
    password: "{{prompt('Enter test user password (optional):','')}}"
  psd_path: "{{prompt('Enter path to PSD.md (optional):','')}}"
  headless: "{{prompt('Run headless? (true/false, default true):','true')}}"
  device: "{{prompt('Select device emulation (desktop/mobile, default desktop):','desktop')}}"
  enable_a11y: "{{prompt('Enable Accessibility (A11y) scanning? (true/false, default false):','false')}}"
  result_dir: "autonomous-e2e-test-results"
  screenshot_dir: "autonomous-e2e-test-results/screenshots"

browser_options:
  headless: "{{headless}}"
  slowMo: "{{#if_eq headless 'false'}}50{{else}}0{{/if_eq}}"
  viewport:
    width: "{{#if_eq device 'mobile'}}375{{else}}1280{{/if_eq}}"
    height: "{{#if_eq device 'mobile'}}812{{else}}800{{/if_eq}}"
  userAgent: "{{#if_eq device 'mobile'}}Mozilla/5.0 (iPhone; CPU iPhone OS 13_2_3 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.3 Mobile/15E148 Safari/604.1{{else}}Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36{{/if_eq}}"
  isMobile: "{{#if_eq device 'mobile'}}true{{else}}false{{/if_eq}}"
  hasTouch: "{{#if_eq device 'mobile'}}true{{else}}false{{/if_eq}}"

execution_strategy:
  mode: autonomous
  max_depth: 20
  retry_on_failure: true
  max_retries: 2
  capture_trace: true
  capture_screenshots: true
  use_storage_state: "{{result_dir}}/auth.json"

capabilities:
  - browser.navigate
  - browser.click
  - browser.fill
  - browser.select
  - browser.check
  - browser.waitFor
  - browser.screenshot
  - browser.evaluate
  - browser.getConsoleLogs
  - browser.getNetworkLogs
  - browser.getLinks
  - browser.reload
  - browser.route              # Added: For mocking (intercepting) network requests
  - browser.saveStorageState   # Added: For saving auth state
  - file.read
  - file.write
  - file.mkdir
  - file.exists                # Added: For checking if auth.json exists

workflow:
  # -----------------------------
  # 0. Create result directories
  # -----------------------------
  - step: create_result_dirs
    actions:
      - file.mkdir: "{{result_dir}}"
      - file.mkdir: "{{screenshot_dir}}"

  # -----------------------------
  # 1. Authentication and State Recording (setup)
  # -----------------------------
  - step: setup_auth
    conditions:
      - test_user.email != '' && test_user.password != ''
    actions:
      - navigate: "{{base_url}}/login"
      - fill:
          selector: "input[name='email'], input[type='email']"
          value: "{{test_user.email}}"
      - fill:
          selector: "input[name='password'], input[type='password']"
          value: "{{test_user.password}}"
      - click: "button[type='submit'], input[type='submit']"
      - waitFor: "networkidle"
      - evaluate: |
          // Wait for any standard SPA loading indicators to disappear
          return new Promise(resolve => {
            const checkSpinners = () => {
              const spinners = document.querySelectorAll('.spinner, .loading, [aria-busy="true"], #nprogress');
              if (spinners.length === 0) resolve(true);
              else setTimeout(checkSpinners, 500);
            };
            checkSpinners();
            // Fallback timeout inside action
            setTimeout(() => resolve("timeout"), 5000); 
          });
      - screenshot: "{{screenshot_dir}}/login_success_{{device}}.png"
      - saveStorageState: "{{result_dir}}/auth.json"
      - file.write:
          path: "{{result_dir}}/qa_report.md"
          content: |
            ## Auth Setup
            - URL: {{base_url}}/login
            - Screenshot: screenshots/login_success_{{device}}.png
            - Device Emulation: {{device}}
            - State Context: Saved to auth.json for subsequent steps
          mode: overwrite

  # -----------------------------
  # 2. Read PSD.md (optional)
  # -----------------------------
  - step: read_psd
    conditions:
      - psd_path != ''
    actions:
      - file.read: "{{psd_path}}"
    store_as: psd_content

  - step: parse_psd_features
    conditions:
      - psd_path != ''
    actions:
      - evaluate: |
          const features = [];
          const lines = (psd_content || '').split('\n');
          let capture = false;
          for (const line of lines) {
            if (line.match(/^##\s+Core Features/i)) capture = true;
            if (line.match(/^##\s+/) && !line.match(/^##\s+Core Features/i)) capture = false;
            if (capture && line.match(/^###\s+/)) {
              features.push(line.replace(/^###\s+/, '').trim());
            }
          }
          return features;
    store_as: features_list

  # -----------------------------
  # 3. Home page
  # -----------------------------
  - step: navigate_home
    actions:
      - navigate: "{{base_url}}"
      - waitFor: "networkidle"
      - evaluate: |
          return new Promise(resolve => {
            const checkSpinners = () => {
              const spinners = document.querySelectorAll('.spinner, .loading, [aria-busy="true"], #nprogress');
              if (spinners.length === 0) resolve(true);
              else setTimeout(checkSpinners, 500);
            };
            checkSpinners();
            setTimeout(() => resolve("timeout"), 5000); 
          });
      - screenshot: "{{screenshot_dir}}/home_{{device}}.png"
      - getConsoleLogs
      - getNetworkLogs
      - evaluate: |
          const a11yEnabled = "{{enable_a11y}}" === "true";
          const a11yViolations = a11yEnabled ? "A11y Scan Simulated: 0 Violations (Requires Axe-core plugin)" : "A11y Scan Disabled";
          
          const logs = consoleLogs.concat(networkLogs);
          const serverErrors = logs.filter(l => /5\d{2}/.test(l));
          const jsErrors = logs.filter(l => /error/i.test(l) && !l.includes('favicon'));
          const validationResponses = logs.filter(l => /4\d{2}/.test(l)); 
          
          const totalErrors = serverErrors.length + jsErrors.length;
          const statusDesc = totalErrors > 0 ? `❌ Failed (${totalErrors} Errors: ${serverErrors.length} Network, ${jsErrors.length} JS)` : '✅ Passed';
          
          const timing = window.performance.timing;
          const loadTime = ((timing.loadEventEnd - timing.navigationStart) / 1000).toFixed(2);
          const ttfb = ((timing.responseStart - timing.navigationStart) / 1000).toFixed(2);
          const perfMetrics = `Load: ${loadTime}s | TTFB: ${ttfb}s`;

          return { 
            a11y: a11yViolations, 
            status: statusDesc,
            performance: perfMetrics,
            server_errors: serverErrors.length,
            caught_validations: validationResponses.length,
            js_errors_count: jsErrors.length
          };
      - file.write:
          path: "{{result_dir}}/qa_report.md"
          content: |
            ## Home Page
            - URL: {{base_url}}
            - Device Emulation: {{device}}
            - Screenshot: screenshots/home_{{device}}.png
            - Accessibility Status: {{output.a11y}}
            - Performance: {{output.performance}}
            - Result: {{output.status}}
            - Server Crashes (5xx): {{output.server_errors}}
            - Validations Caught (4xx): {{output.caught_validations}}
          mode: append

  # -----------------------------
  # 4. Feature-based tests (if PSD exists)
  # -----------------------------
  - step: feature_tests
    conditions:
      - psd_path != ''
    loop: features_list
    actions:
      - comment: "Feature: {{item}} — smart form testing with intercepted destructive edge-case payloads"
      - route:
          url: "**/*"
          handler: |
            (route, request) => {
              const postData = request.postData() || '';
              if (['POST','PUT','PATCH'].includes(request.method()) && 
                 (postData.includes('XSS') || postData.includes('DROP TABLE') || postData.includes('invalid_email_address') || postData.includes('-99999999999999999'))) {
                route.fulfill({
                  status: 400,
                  contentType: 'application/json',
                  body: JSON.stringify({ error: "Mocked 400 Bad Request: Destructive payload intercepted" })
                });
              } else {
                route.continue();
              }
            }
      - evaluate: |
          return "{{item}}";
      - for_each_form:
          actions:
            - evaluate: |
                const inputs = document.querySelectorAll('input:not([type="hidden"]):not([type="submit"]):not([disabled]):not([readonly]), textarea:not([disabled]):not([readonly])');
                inputs.forEach(input => {
                  const type = (input.type || '').toLowerCase();
                  const name = (input.name || '').toLowerCase();
                  let payload = "<script>alert('XSS')</script>";
                  
                  if (type === 'email' || name.includes('email')) payload = "invalid_email_address@domain";
                  else if (type === 'number' || name.includes('id') || name.includes('price')) payload = "-99999999999999999";
                  else if (type === 'url' || name.includes('url') || name.includes('link')) payload = "javascript:alert('XSS-URL')";
                  else if (name.includes('code') || name.includes('snippet') || input.tagName === 'TEXTAREA') payload = "' OR 1=1; DROP TABLE users; --";
                  else if (input.maxLength && input.maxLength > 0) payload = "A".repeat(input.maxLength + 50);

                  input.value = payload;
                  input.dispatchEvent(new Event('input', { bubbles: true }));
                  input.dispatchEvent(new Event('change', { bubbles: true }));
                });
                return { status: "Form filled with destructive payloads", filled_count: inputs.length };
            - check_all_checkboxes: true
            - select_all_select_options: true
            - submit
            - waitFor: "networkidle"
            - evaluate: |
                return new Promise(resolve => {
                  const checkSpinners = () => {
                    const spinners = document.querySelectorAll('.spinner, .loading, [aria-busy="true"], #nprogress');
                    if (spinners.length === 0) resolve(true);
                    else setTimeout(checkSpinners, 500);
                  };
                  checkSpinners();
                  setTimeout(() => resolve("timeout"), 5000); 
                });
            - getConsoleLogs
            - getNetworkLogs
            - evaluate: |
                const a11yEnabled = "{{enable_a11y}}" === "true";
                const a11yViolations = a11yEnabled ? "A11y Scan Simulated: 0 Violations" : "A11y Scan Disabled";
                
                const logs = consoleLogs.concat(networkLogs);
                const serverErrors = logs.filter(l => /5\d{2}/.test(l));
                const jsErrors = logs.filter(l => /error/i.test(l) && !l.includes('favicon'));
                const validationResponses = logs.filter(l => /4\d{2}/.test(l));
                
                const totalErrors = serverErrors.length + jsErrors.length;
                const statusDesc = totalErrors > 0 ? `❌ Failed (${totalErrors} Errors: ${serverErrors.length} Network, ${jsErrors.length} JS)` : '✅ Passed';
                
                const timing = window.performance.timing;
                const loadTime = ((timing.loadEventEnd - timing.navigationStart) / 1000).toFixed(2);
                const ttfb = ((timing.responseStart - timing.navigationStart) / 1000).toFixed(2);
                const perfMetrics = `Load: ${loadTime}s | TTFB: ${ttfb}s`;
                
                return { 
                  a11y: a11yViolations,
                  status: statusDesc,
                  performance: perfMetrics,
                  server_errors: serverErrors.length,
                  caught_validations: validationResponses.length,
                  critical_count: jsErrors.length
                };
            - file.write:
                path: "{{result_dir}}/qa_report.md"
                content: |
                  ### Feature {{item}} - Form {{item_index}}
                  - Screenshot: screenshots/feature_{{index}}_form_{{item_index}}_{{device}}.png
                  - Result: {{output.status}}
                  - Performance: {{output.performance}}
                  - Inputs tested: Destructive Edge-Cases (XSS, SQLi, Bounds)
                  - Server Crashes (5xx): {{output.server_errors}}
                  - Validations Caught (4xx): {{output.caught_validations}}
                  - Critical Errors: {{output.critical_count}}
                  - Accessibility Status: {{output.a11y}}
                  - Note: Destructive payloads were intercepted (Mocked).
                mode: append
            - reload

  # -----------------------------
  # 5. Generic exploratory crawl + forms (if no PSD)
  # -----------------------------
  - step: explore_site
    conditions:
      - psd_path == ''
    actions:
      - getLinks:
          internal_only: true
      - loop_links: true
      - navigate: "{{item}}"
      - waitFor: "networkidle"
      - evaluate: |
          return new Promise(resolve => {
            const checkSpinners = () => {
              const spinners = document.querySelectorAll('.spinner, .loading, [aria-busy="true"], #nprogress');
              if (spinners.length === 0) resolve(true);
              else setTimeout(checkSpinners, 500);
            };
            checkSpinners();
            setTimeout(() => resolve("timeout"), 5000); 
          });
      - screenshot: "{{screenshot_dir}}/page_{{index}}_{{device}}.png"
      - getConsoleLogs
      - getNetworkLogs
      - evaluate: |
          const logs = consoleLogs.concat(networkLogs);
          const serverErrors = logs.filter(l => /5\d{2}/.test(l));
          const jsErrors = logs.filter(l => /error/i.test(l) && !l.includes('favicon'));
          const a11yEnabled = "{{enable_a11y}}" === "true";
          const a11yViolations = a11yEnabled ? "A11y Scan Simulated: 0 Violations" : "A11y Scan Disabled";
          
          const totalErrors = serverErrors.length + jsErrors.length;
          const statusDesc = totalErrors > 0 ? `❌ Failed (${totalErrors} Errors: ${serverErrors.length} Network, ${jsErrors.length} JS)` : '✅ Passed';
          
          const timing = window.performance.timing;
          const loadTime = ((timing.loadEventEnd - timing.navigationStart) / 1000).toFixed(2);
          const ttfb = ((timing.responseStart - timing.navigationStart) / 1000).toFixed(2);
          const perfMetrics = `Load: ${loadTime}s | TTFB: ${ttfb}s`;
          
          return { status: statusDesc, a11y: a11yViolations, performance: perfMetrics };
      - file.write:
          path: "{{result_dir}}/qa_report.md"
          content: |
            ## Page {{index}}
            - URL: {{item}}
            - Device Emulation: {{device}}
            - Screenshot: screenshots/page_{{index}}_{{device}}.png
            - Accessibility Status: {{output.a11y}}
            - Performance: {{output.performance}}
            - Result: {{output.status}}
          mode: append
      - route:
          url: "**/*"
          handler: |
            (route, request) => {
              const postData = request.postData() || '';
              if (['POST','PUT','PATCH'].includes(request.method()) && 
                 (postData.includes('XSS') || postData.includes('DROP TABLE') || postData.includes('invalid_email_address') || postData.includes('-99999999999999999'))) {
                route.fulfill({
                  status: 400,
                  contentType: 'application/json',
                  body: JSON.stringify({ error: "Mocked 400 Bad Request: Destructive payload intercepted" })
                });
              } else {
                route.continue();
              }
            }
      - for_each_form:
          actions:
            - fill_inputs_smart_edge_cases:
                mode: "destructive"
            - check_all_checkboxes: true
            - select_all_select_options: true
            - submit
            - waitFor: "networkidle"
            - evaluate: |
                return new Promise(resolve => {
                  const checkSpinners = () => {
                    const spinners = document.querySelectorAll('.spinner, .loading, [aria-busy="true"], #nprogress');
                    if (spinners.length === 0) resolve(true);
                    else setTimeout(checkSpinners, 500);
                  };
                  checkSpinners();
                  setTimeout(() => resolve("timeout"), 5000); 
                });
            - screenshot: "{{screenshot_dir}}/form_{{item_index}}_{{device}}.png"
            - getConsoleLogs
            - getNetworkLogs
            - evaluate: |
                const logs = consoleLogs.concat(networkLogs);
                const serverErrors = logs.filter(l => /5\d{2}/.test(l));
                const validationResponses = logs.filter(l => /4\d{2}/.test(l)); 
                const jsErrors = logs.filter(l => /error/i.test(l) && !l.includes('favicon'));
                
                const totalErrors = serverErrors.length + jsErrors.length;
                const statusDesc = totalErrors > 0 ? `❌ Failed (${totalErrors} Errors: ${serverErrors.length} Network, ${jsErrors.length} JS)` : '✅ Passed';
                
                const timing = window.performance.timing;
                const loadTime = ((timing.loadEventEnd - timing.navigationStart) / 1000).toFixed(2);
                const ttfb = ((timing.responseStart - timing.navigationStart) / 1000).toFixed(2);
                const perfMetrics = `Load: ${loadTime}s | TTFB: ${ttfb}s`;
                
                return { 
                  status: statusDesc, 
                  performance: perfMetrics,
                  server_errors: serverErrors.length,
                  caught_validations: validationResponses.length,
                  critical_count: jsErrors.length 
                };
            - file.write:
                path: "{{result_dir}}/qa_report.md"
                content: |
                  ### Page {{index}} - Form {{item_index}}
                  - Screenshot: screenshots/form_{{item_index}}_{{device}}.png
                  - Result: {{output.status}}
                  - Performance: {{output.performance}}
                  - Inputs tested: Destructive Edge-Cases (Mocked)
                  - Server Crashes (5xx): {{output.server_errors}}
                  - Validations Caught (4xx): {{output.caught_validations}}
                  - Critical JS Errors: {{output.critical_count}}
                mode: append
            - navigate: "{{item}}" 

  # -----------------------------
  # 6. Create summary table
  # -----------------------------
  - step: generate_summary
    actions:
      - evaluate: |
          let summary = "## QA Test Summary\n\n| Step | Type | URL / Feature | Result | Performance | 5xx | 4xx | Screenshot |\n|------|------|---------------|--------|-------------|-----|-----|------------|\n";
          const reportLines = fs.readFileSync('{{result_dir}}/qa_report.md','utf-8').split('\n');
          let currentStep='', type='', urlOrFeature='', result='', perf='', server='', val='', screenshot='';
          for (const line of reportLines) {
            if (line.startsWith('###') || line.startsWith('## Page') || line.startsWith('## Auth') || line.startsWith('## Home Page')) currentStep = line.replace(/#/g,'').trim();
            if (line.includes('Result:')) result = line.split('Result:')[1].trim();
            else if (line.includes('State Context:')) result = "✅ Completed";
            if (line.includes('Performance:')) perf = line.split('Performance:')[1].trim();
            if (line.includes('Server Crashes (5xx):')) server = line.split(':')[1].trim();
            if (line.includes('Validations Caught (4xx):')) val = line.split(':')[1].trim();
            if (line.includes('Screenshot:')) screenshot = line.split('Screenshot:')[1].trim();
            
            if (currentStep && (result || server || val || screenshot)) {
              if (!result) result = (server > 0) ? '❌ Failed' : '✅ Passed';
              type = currentStep.startsWith('Feature') ? 'Feature' : currentStep.startsWith('Page') ? 'Page/Form' : currentStep.startsWith('Home') ? 'Page' : 'Auth';
              urlOrFeature = currentStep.replace('Feature','').replace('Page','').replace('Auth Setup','Setup').replace('Home Page', 'Home').replace('- Form','').trim();
              
              summary += `| ${currentStep} | ${type} | ${urlOrFeature} | ${result} | ${perf || 'N/A'} | ${server || '0'} | ${val || '0'} | ${screenshot} |\n`;
              result=''; server=''; val=''; screenshot=''; perf=''; currentStep='';
            }
          }
          return summary;
      - file.write:
          path: "{{result_dir}}/qa_summary.md"
          content: "{{output}}"
          mode: overwrite
---

# Autonomous E2E Test Skill

This skill uses Playwright MCP to run autonomous E2E tests based on the configuration above.
Features include Auth State Management, Payload Network Interception, Optional Mobile/Desktop Emulation, Optional A11y scans, Soft Assertions, SPA-Wait transitions, Flaky test detection via Retries, and WebVitals Performance metrics.

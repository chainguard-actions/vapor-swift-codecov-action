<!-- markdownlint-disable -->

# Hardening Report: vapor--swift-codecov-action/v0.3.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **vapor--swift-codecov-action/v0.3.5** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): in step 'determine-package-info', the env vars PACKAGE_PATH and BUILD_PARAMETERS come from inputs.package_path and inputs.build_parameters and are expanded unquoted inside command substitutions: `swift test ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-codecov-path`, `swift build ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-bin-path` and `swift package ${PACKAGE_PATH} describe ...`. These are not array assignments with a shellcheck directive, so the exemption does not apply.

Locations:

- `action.yml:50`
- `action.yml:56`
- `action.yml:57`

### script-injection (severity: high)

Rule (b): in step 'convert-coverage-report', the line `$(eval echo ${COVERAGE_OBJECTS})` expands the inherited env var COVERAGE_OBJECTS unquoted and runs it through eval. Its value is built from paths derived from inputs (package_path, build_parameters, and the package name). It is set through GITHUB_ENV, so any later step or env var in the caller can also control it. Because eval re-parses the value, shell metacharacters such as $(...), ; and backticks in it would run as commands.

Locations:

- `action.yml:99`

### github-env-injection (severity: high)

Step 'determine-package-info' writes `echo "COVERAGE_OBJECTS=${covobjs}" >>"${GITHUB_ENV}"` and `echo "COVERAGE_DATA=${covpath}" >>"${GITHUB_ENV}"`. covobjs and covpath come from swift command output that runs with the untrusted PACKAGE_PATH/BUILD_PARAMETERS inputs, and include the package name and bin path. Nothing strips newlines (printf '%s' | tr -d '\n\r') before the write, so a value containing a newline could add extra environment variables.

Locations:

- `action.yml:69`

### github-env-injection (severity: high)

Step 'convert-coverage-report' builds `params={...}` with printf from env vars that hold untrusted inputs (codecov_token, package_path, base_sha, flags, name, override_* and others) and appends it to $GITHUB_OUTPUT. It does not strip newlines first and does not use a random heredoc delimiter, so an input containing a newline can inject extra step outputs, including a forged 'params' that gets passed to codecov-action via fromJSON.

Locations:

- `action.yml:102`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index c9ba9df..748b1dd 100644
--- a/action.yml
+++ b/action.yml
@@ -40,6 +40,23 @@ inputs:
 runs:
   using: composite
   steps:
     
     - id: determine-package-info
       shell: bash
@@ -47,14 +64,18 @@ runs:
         PACKAGE_PATH: ${{ inputs.package_path != '' && format('--package-path={0}', inputs.package_path) || '' }}
         BUILD_PARAMETERS: ${{ format('{0}', inputs.build_parameters) }}
       run: |
-        covpath="$(dirname "$(swift test ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-codecov-path)")/default.profdata"
+        build_params=()
+        if [ -n "$BUILD_PARAMETERS" ]; then
+          read -r -d '' -a build_params <<< "$BUILD_PARAMETERS" || true
+        fi
+        covpath="$(dirname "$(swift test ${PACKAGE_PATH:+"$PACKAGE_PATH"} ${build_params[@]+"${build_params[@]}"} --show-codecov-path)")/default.profdata"
         
         # When the swiftbuild build system is used, the coverage objects are distinct shared libraries. When the legacy
         # build system is used, the .xctest binary is the coverage object. When building on macOS with the legacy build
         # system, the .xctest path will be a bundle with an executable.
         
-        binpath="$(swift build ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-bin-path)"
-        pkgname="$(swift package ${PACKAGE_PATH} describe --type json | fgrep -v 'Found unhandled resource at' | perl -e 'use JSON::PP; print (decode_json(join("",(<>)))->{name});')"
+        binpath="$(swift build ${PACKAGE_PATH:+"$PACKAGE_PATH"} ${build_params[@]+"${build_params[@]}"} --show-bin-path)"
+        pkgname="$(swift package ${PACKAGE_PATH:+"$PACKAGE_PATH"} describe --type json | fgrep -v 'Found unhandled resource at' | perl -e 'use JSON::PP; print (decode_json(join("",(<>)))->{name});')"
         if [[ -d "${binpath}/${pkgname}PackageTests.xctest" ]]; then
           covobjs="--object='${binpath}/${pkgname}PackageTests.xctest/Contents/macOS/${pkgname}PackageTests'"
         elif [[ -x "${binpath}/${pkgname}PackageTests.xctest" ]]; then
@@ -66,8 +87,10 @@ runs:
           covobjs="${covobjs/% /}"
         fi
 
-        echo "COVERAGE_OBJECTS=${covobjs}" >>"${GITHUB_ENV}"
-        echo "COVERAGE_DATA=${covpath}" >>"${GITHUB_ENV}"
+        safe_covobjs="$(printf '%s' "${covobjs}" | tr -d '\n\r')"
+        safe_covpath="$(printf '%s' "${covpath}" | tr -d '\n\r')"
+        echo "COVERAGE_OBJECTS=${safe_covobjs}" >>"${GITHUB_ENV}"
+        echo "COVERAGE_DATA=${safe_covpath}" >>"${GITHUB_ENV}"
 
     - id: convert-coverage-report
       env:
@@ -92,24 +115,40 @@ runs:
         VERBOSE:        ${{ inputs.verbose            != '' && format(',"verbose":"{0}"',            inputs.verbose)            || '' }}
       shell: bash
       run: |
+        # Split COVERAGE_OBJECTS (of the form --object='path' --object='path') honoring quotes, without eval.
+        cov_objs=()
+        if [ -n "${COVERAGE_OBJECTS}" ]; then
+          printf '%s' "${COVERAGE_OBJECTS}" | xargs -r true >/dev/null
+          while IFS= read -r -d '' t; do cov_objs+=("$t"); done \
+            < <(printf '%s' "${COVERAGE_OBJECTS}" | xargs -r sh -c 'printf "%s\0" "$@"' sh)
+        fi
+
         $(which xcrun || true) llvm-cov show \
             --format=text \
             --ignore-filename-regex='/\.build/.*' \
             --instr-profile="${COVERAGE_DATA}" \
-            $(eval echo ${COVERAGE_OBJECTS}) \
+            ${cov_objs[@]+"${cov_objs[@]}"} \
             >"${PACKAGE_PATH}codecov.txt"
 
-        printf 'params={"token":"%s","files":"codecov.txt","disable_search":true,"working-directory":"%s"%s%s%s%s}' \
-          "${TOKEN}" \
-          "${PACKAGE_PATH}" \
-          "${ROOTDIR}" \
-          "${BASE_SHA}${CODECV_YML_PTH}${DIS_FILE_FIXES}${DISABLE_TELEM}${DRY_RUN}${ENV_VARS}${FAIL_CI_IF_ERR}" \
-          "${FLAGS}${OVERRIDE_BRNCH}${OVERRIDE_BUILD}${OVERRIDE_B_URL}${OVERRIDE_COMIT}${OVERRIDE_PR}" \
-          "${NAME}${SWIFT_PROJECT}${VERBOSE}" \
+        sanitize() { printf '%s' "$1" | tr -d '\n\r'; }
+        s_token="$(sanitize "${TOKEN}")"
+        s
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

I fixed every finding in action.yml. Nothing has been run yet, so none of this is tested.

Step determine-package-info:
- BUILD_PARAMETERS is turned into an array with `build_params=($BUILD_PARAMETERS)` and a shellcheck directive. This splits and globs it exactly like upstream's unquoted expansion did, and gives no arguments when the input is empty.
- PACKAGE_PATH (a single `--package-path=...` flag) is now passed as `${PACKAGE_PATH:+"$PACKAGE_PATH"}`. One behaviour change: upstream split it on spaces, so a package path containing a space used to break and is now passed through whole.
- Newlines are stripped from COVERAGE_OBJECTS and COVERAGE_DATA before they are written to GITHUB_ENV.

Step convert-coverage-report:
- The `eval echo ${COVERAGE_OBJECTS}` is gone. The value is now split with xargs, which handles the quotes in its `--object='path'` entries. An unmatched quote stops the step with an error instead of silently dropping arguments. The objects reach llvm-cov as an array, so nothing in the value is executed.
- The params JSON is built into a variable first, then has newlines stripped and is written as `params=...` to GITHUB_OUTPUT. A newline inside a JSON string would be invalid anyway, so stripping changes nothing for valid input.

This repeats what the previous harden did, with one deliberate difference: it used `read -a` for BUILD_PARAMETERS, which does not expand glob patterns the way upstream did, so I used the unquoted array assignment instead.


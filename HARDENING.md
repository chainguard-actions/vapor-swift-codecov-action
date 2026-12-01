<!-- markdownlint-disable -->

# Hardening Report: vapor--swift-codecov-action/v0.3.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **vapor--swift-codecov-action/v0.3.7** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): in step 'determine-package-info', the env vars PACKAGE_PATH and BUILD_PARAMETERS come from inputs.package_path and inputs.build_parameters, and the script expands them unquoted in shell commands, e.g. `covpath="$(dirname "$(swift test ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-codecov-path)")/default.profdata"`. The same happens in the `swift build ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-bin-path` (line 57) and `swift package ${PACKAGE_PATH} describe` (line 58) commands. None of these are array assignments with a shellcheck directive, so the exemption does not apply.

Locations:

- `action.yml:50`
- `action.yml:57`
- `action.yml:58`

### script-injection (severity: high)

Rule (b): in step 'convert-coverage-report', the script expands the inherited env var COVERAGE_OBJECTS unquoted and runs it through eval: `$(eval echo ${COVERAGE_OBJECTS})`. The calling workflow can control COVERAGE_OBJECTS: it is built from paths that depend on the inputs and written to GITHUB_ENV by the previous step, and composite actions inherit env. Running it through eval executes any shell metacharacters, command substitutions or quotes in the value.

Locations:

- `action.yml:110`

### github-env-injection (severity: high)

Step 'determine-package-info' writes `COVERAGE_OBJECTS=${covobjs}` and `COVERAGE_DATA=${covpath}` to $GITHUB_ENV without the `printf '%s' ... | tr -d '\n\r'` step. Both values come from the output of swift commands run with the untrusted inputs package_path and build_parameters, and from file paths found on disk. A value containing a newline could inject extra environment variables.

Locations:

- `action.yml:80`
- `action.yml:81`

### github-env-injection (severity: high)

Step 'convert-coverage-report' writes `params={...}` to $GITHUB_OUTPUT with printf. The value is built from many untrusted inputs passed through env vars (TOKEN, PACKAGE_PATH, ROOTDIR, BASE_SHA, FLAGS, NAME, OVERRIDE_*, etc.), and none of them go through `tr -d '\n\r'` first. A newline in any of these inputs would inject extra step outputs.

Locations:

- `action.yml:113`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1dcb0b1..ed8caad 100644
--- a/action.yml
+++ b/action.yml
@@ -40,6 +40,23 @@ inputs:
 runs:
   using: composite
   steps:
     
     - id: determine-package-info
       shell: bash
@@ -47,38 +64,56 @@ runs:
         PACKAGE_PATH: ${{ inputs.package_path != '' && format('--package-path={0}', inputs.package_path) || '' }}
         BUILD_PARAMETERS: ${{ format('{0}', inputs.build_parameters) }}
       run: |
-        covpath="$(dirname "$(swift test ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-codecov-path)")/default.profdata"
+        build_args=()
+        if [ -n "$BUILD_PARAMETERS" ]; then
+          read -r -d '' -a build_args <<< "$BUILD_PARAMETERS" || true
+        fi
+
+        codecov_path="$(swift test ${PACKAGE_PATH:+"$PACKAGE_PATH"} ${build_args[@]+"${build_args[@]}"} --show-codecov-path)"
+        covpath="$(dirname "$codecov_path")/default.profdata"
         
         # When the swiftbuild build system is used, the coverage objects are distinct shared libraries. When the legacy
         # build system is used, the .xctest binary is the coverage object. When building on macOS with the legacy build
         # system, the .xctest path will be a bundle with an executable. And when building on macOS with Xcode 27+, there
         # will be multiple .xctest bundles.
         
-        binpath="$(swift build ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-bin-path)"
-        pkgname="$(swift package ${PACKAGE_PATH} describe --type json | fgrep -v 'Found unhandled resource at' | perl -e 'use JSON::PP; print (decode_json(join("",(<>)))->{name});')"
+        binpath="$(swift build ${PACKAGE_PATH:+"$PACKAGE_PATH"} ${build_args[@]+"${build_args[@]}"} --show-bin-path)"
+        pkgname="$(swift package ${PACKAGE_PATH:+"$PACKAGE_PATH"} describe --type json | fgrep -v 'Found unhandled resource at' | perl -e 'use JSON::PP; print (decode_json(join("",(<>)))->{name});')"
+        objs=()
         if [[ -d "${binpath}/${pkgname}PackageTests.xctest" ]]; then
-          covobjs="--object='${binpath}/${pkgname}PackageTests.xctest/Contents/macOS/${pkgname}PackageTests'"
+          objs+=("${binpath}/${pkgname}PackageTests.xctest/Contents/macOS/${pkgname}PackageTests")
         elif [[ -x "${binpath}/${pkgname}PackageTests.xctest" ]]; then
-          covobjs="--object='${binpath}/${pkgname}PackageTests.xctest'"
+          objs+=("${binpath}/${pkgname}PackageTests.xctest")
         elif [[ -n "$(find "${binpath}" -name '*.xctest' -print)" ]]; then
           for obj in "${binpath}/"*".xctest"; do
-            covobjs+="--object='${obj}/Contents/macOS/$(basename "${obj}" | sed -Ee 's/\.xctest//')' "
+            objs+=("${obj}/Contents/macOS/$(basename "${obj}" | sed -Ee 's/\.xctest//')")
           done
-          covobjs="${covobjs/% /}"
         elif [[ -n "$(find "${binpath}" -name '*.lib' -print)" ]]; then
           for obj in "${binpath}/"*"-test-runner"; do
-            covobjs+="--object='${obj/-test-runner/.lib}' "
+            objs+=("${obj/-test-runner/.lib}")
           done
-          covobjs="${covobjs/% /}"
         else
           for obj in "${binpath}/"*"-test-runner"; do
-            covobjs+="--object='${obj/-test-runner/.so}' "
+            objs+=("${obj/-test-runner/.so}")
           done
-          covobjs="${covobjs/% /}"
         fi
 
-        echo "COVERAGE_OBJECTS=${covobjs}" >>"${GITHUB_ENV}"
-        echo "COVERAGE_DATA=${covpath}" >>"${GITHUB_ENV}"
+        # Store the object list NUL-separated in a file so the next step can read it without eval.
+        objs_file="${RUNNER_TEMP:-/tmp}/swift-codecov-objects-$(od -An -N8 -tx1 /dev/urandom | tr -d ' \n')"
+        : >"$objs_file"
+        covobjs=""
+        for obj in ${objs[@]+"${objs[@]}"}; do
+          printf '%s\0' "$obj" >>"$objs_file"
+          covobjs+="--object='${obj}' "
+        done
+        covobjs="${covobjs/% /}"
+
+        safe_covobjs="$(printf '%s' "$covobjs" | tr -d '\n\r')"
+        safe_covpath="$(printf '%s' "$covpath" | tr -d '\n\r')"
+        safe_objs_file="$(printf '%s' "$objs_file" | tr -d '\
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

All changes are in action.yml.
- determine-package-info: build_parameters is now split into an array with an unquoted assignment (`build_args=($BUILD_PARAMETERS)`, with a shellcheck disable). It splits on whitespace and expands globs the same way upstream's unquoted use did. PACKAGE_PATH is passed as ${PACKAGE_PATH:+"$PACKAGE_PATH"}. The coverage objects are collected in a bash array and also written NUL-separated to a temp file with a random name, listed in SWIFT_CODECOV_OBJECTS_FILE. COVERAGE_OBJECTS, COVERAGE_DATA and the file path have newlines stripped (tr -d '\n\r') before they are written to GITHUB_ENV. COVERAGE_OBJECTS is still written so callers that read it keep working. The swift test codecov-path call keeps upstream's tolerance of failure with `|| true`, because upstream's nested dirname hid that exit status.
- convert-coverage-report: removed `$(eval echo ${COVERAGE_OBJECTS})`. The step now reads the object list from the NUL-separated file into an array of --object=<path> arguments. The params JSON is captured into a variable, newlines are stripped, and the result is written to GITHUB_OUTPUT.
- The previous harden's fix is re-applied, with one change: build_parameters is split with an unquoted array assignment instead of `read -a`, so globs still expand as they did upstream.


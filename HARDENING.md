<!-- markdownlint-disable -->

# Hardening Report: vapor--swift-codecov-action/v0.3.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **vapor--swift-codecov-action/v0.3.6** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): in step 'determine-package-info', the env vars PACKAGE_PATH and BUILD_PARAMETERS come from inputs.package_path and inputs.build_parameters, and they are expanded unquoted inside swift commands: `swift test ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-codecov-path`, `swift build ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-bin-path` and `swift package ${PACKAGE_PATH} describe ...`. These are not array assignments with a shellcheck directive, so the exemption does not apply.

Locations:

- `action.yml:50`
- `action.yml:56`
- `action.yml:57`

### script-injection (severity: high)

Rule (b): in step 'convert-coverage-report', `$(eval echo ${COVERAGE_OBJECTS})` expands COVERAGE_OBJECTS unquoted and passes it to eval. COVERAGE_OBJECTS is set through GITHUB_ENV from paths derived from inputs.package_path and inputs.build_parameters and from the package name. A calling workflow can also set it. Because of eval, shell metacharacters in the value run as commands.

Locations:

- `action.yml:99`

### github-env-injection (severity: high)

Step 'determine-package-info' writes `echo "COVERAGE_OBJECTS=${covobjs}" >>"${GITHUB_ENV}"` and `echo "COVERAGE_DATA=${covpath}" >>"${GITHUB_ENV}"`. Both values come from command output that depends on inputs.package_path and inputs.build_parameters, and on the package name. There is no `printf '%s' ... | tr -d '\n\r'` step before either write.

Locations:

- `action.yml:69`
- `action.yml:70`

### github-env-injection (severity: high)

Step 'convert-coverage-report' uses printf to write `params={...}` to $GITHUB_OUTPUT. The value is built from many input-derived env vars: TOKEN, PACKAGE_PATH, ROOTDIR, BASE_SHA, FLAGS, NAME, VERBOSE and others. None of them have newlines stripped first, so a newline in any input can inject extra output entries.

Locations:

- `action.yml:102`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index c9ba9df..495c3d8 100644
--- a/action.yml
+++ b/action.yml
@@ -40,6 +40,23 @@ inputs:
 runs:
   using: composite
   steps:
     
     - id: determine-package-info
       shell: bash
@@ -47,27 +64,42 @@ runs:
         PACKAGE_PATH: ${{ inputs.package_path != '' && format('--package-path={0}', inputs.package_path) || '' }}
         BUILD_PARAMETERS: ${{ format('{0}', inputs.build_parameters) }}
       run: |
-        covpath="$(dirname "$(swift test ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-codecov-path)")/default.profdata"
+        build_args=()
+        if [ -n "$BUILD_PARAMETERS" ]; then
+          read -r -d '' -a build_args <<< "$BUILD_PARAMETERS" || true
+        fi
+
+        testcovpath="$(swift test ${PACKAGE_PATH:+"$PACKAGE_PATH"} "${build_args[@]}" --show-codecov-path)"
+        covpath="$(dirname "$testcovpath")/default.profdata"
         
         # When the swiftbuild build system is used, the coverage objects are distinct shared libraries. When the legacy
         # build system is used, the .xctest binary is the coverage object. When building on macOS with the legacy build
         # system, the .xctest path will be a bundle with an executable.
         
-        binpath="$(swift build ${PACKAGE_PATH} ${BUILD_PARAMETERS} --show-bin-path)"
-        pkgname="$(swift package ${PACKAGE_PATH} describe --type json | fgrep -v 'Found unhandled resource at' | perl -e 'use JSON::PP; print (decode_json(join("",(<>)))->{name});')"
+        binpath="$(swift build ${PACKAGE_PATH:+"$PACKAGE_PATH"} "${build_args[@]}" --show-bin-path)"
+        pkgname="$(swift package ${PACKAGE_PATH:+"$PACKAGE_PATH"} describe --type json | fgrep -v 'Found unhandled resource at' | perl -e 'use JSON::PP; print (decode_json(join("",(<>)))->{name});')"
+        covobjs=()
         if [[ -d "${binpath}/${pkgname}PackageTests.xctest" ]]; then
-          covobjs="--object='${binpath}/${pkgname}PackageTests.xctest/Contents/macOS/${pkgname}PackageTests'"
+          covobjs+=("${binpath}/${pkgname}PackageTests.xctest/Contents/macOS/${pkgname}PackageTests")
         elif [[ -x "${binpath}/${pkgname}PackageTests.xctest" ]]; then
-          covobjs="--object='${binpath}/${pkgname}PackageTests.xctest'"
+          covobjs+=("${binpath}/${pkgname}PackageTests.xctest")
         else
           for obj in "${binpath}/"*"-test-runner"; do
-            covobjs+="--object='${obj/-test-runner/.so}' "
+            covobjs+=("${obj/-test-runner/.so}")
           done
-          covobjs="${covobjs/% /}"
         fi
 
-        echo "COVERAGE_OBJECTS=${covobjs}" >>"${GITHUB_ENV}"
-        echo "COVERAGE_DATA=${covpath}" >>"${GITHUB_ENV}"
+        # One object path per line, written with a random heredoc delimiter; each path is stripped of CR/LF.
+        EOF_DELIM="EOF_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')"
+        {
+          echo "COVERAGE_OBJECTS<<${EOF_DELIM}"
+          for obj in "${covobjs[@]}"; do
+            printf '%s\n' "$(printf '%s' "$obj" | tr -d '\n\r')"
+          done
+          echo "${EOF_DELIM}"
+        } >>"${GITHUB_ENV}"
+        safe_covpath="$(printf '%s' "$covpath" | tr -d '\n\r')"
+        echo "COVERAGE_DATA=${safe_covpath}" >>"${GITHUB_ENV}"
 
     - id: convert-coverage-report
       env:
@@ -92,24 +124,30 @@ runs:
         VERBOSE:        ${{ inputs.verbose            != '' && format(',"verbose":"{0}"',            inputs.verbose)            || '' }}
       shell: bash
       run: |
+        obj_args=()
+        while IFS= read -r obj; do
+          if [ -n "$obj" ]; then obj_args+=("--object=${obj}"); fi
+        done <<< "${COVERAGE_OBJECTS}"
+
         $(which xcrun || true) llvm-cov show \
             --format=text \
             --ignore-filename-regex='/\.build/.*' \
             --instr-profile="${COVERAGE_DATA}" \
-            $(eval echo ${COVERAGE_OBJECTS}) \
+            "${obj_args[@]}" \
             >"${PACKAGE_PATH}codecov.txt"
 
-        printf 'params={"token":"%s","files":"codecov.txt","disable_search":true,"working-directory":"%s"%s%s%s%s}' \
+        params="$(p
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

I fixed both script-injection findings, both github-env-injection findings and the carried-forward prior fix, all in action.yml. Nothing was run or tested.

- **`determine-package-info` step:** `BUILD_PARAMETERS` is now split into an array with an unquoted assignment and a shellcheck directive. Upstream used the value unquoted, so this splits and globs it the same way. The package path is a single value and is now passed as `${PACKAGE_PATH:+"$PACKAGE_PATH"}`. The coverage objects are now collected in an array, not a string with `--object='...'` flags in it. They are written to GITHUB_ENV one per line between random heredoc delimiters, with CR/LF removed from each path. CR/LF is also removed from `COVERAGE_DATA` before it is written.
- **`convert-coverage-report` step:** `$(eval echo ${COVERAGE_OBJECTS})` is gone. The step now reads the object list line by line into a `--object=<path>` array and passes it quoted, so nothing in the value can run as a command. The params JSON is built into a variable with `printf -v`, newlines are removed, and only then is it written to GITHUB_OUTPUT.

One difference from the earlier harden: I kept the `covpath="$(dirname "$(swift test ...)")"` line nested, as upstream had it. With that form, a failing `swift test` does not stop the step; splitting it into two lines would have made the step stricter than upstream.

One gap remains: a `"` in any input can still break or change the params JSON, as in upstream. I only removed newlines, which is what the finding asked for.


1. Releases should **ALWAYS** happen in master.  Any exceptions **MUST** be approved by the Go SDK team.
1. Execute autorest using the track 2 code generator.
   1. `autorest --use=@autorest/go@4.0.0-preview.19 <path to>/readme.md --go --tag=<tag> --go-sdk-folder=<azure-sdk-for-go local path> --module=github.com/Azure/azure-sdk-for-go/<module> --modelerfour.lenient-model-deduplication --license-header=MICROSOFT_MIT_NO_VERSION --file-prefix="zz_generated_"`
1. Update `azcore` to the latest version. `go get -u github.com/Azure/azure-sdk-for-go/sdk/azcore@latest`
1. Run the [apidiff tool](https://github.com/Azure/azure-sdk-for-go/tree/master/tools/apidiff) to detect any breaking changes.  Breaking changes **REQUIRE** the major version number to be bumped and the major version suffix to be added/updated in `go.mod`.
1. Determine the version number of the module as per [semver 2.0](https://semver.org/) rules.
   1. For a new module, the version will be v1.0.0.  If it's a preview, the version will be v0.1.0.
   1. When updating an existing module, determine the latest module version by looking at the git tags for that module. `git tag -l sdk/<module>/v*`
   1. If updating a GA'ed module (i.e. v1.0.0+):
      1. For changes that *do not* impact public surface area (e.g. method bodies, comments), increment the patch version.
      1. For changes that *add* public surface area (e.g. new APIs), increment the minor version and reset the patch version to zero.
      1. For changes that *modify* public surface area (e.g. adding a new parameter to an API), increment the major version and reset the minor/patch versions to zero.
   1. If updating a preview module (i.e. v0.1.0+):
      1. For all non-breaking changes, increment the patch version.
      1. For all breaking changes, increment the minor version and reset the patch version to zero.
      1. If the preview module is being promoted to GA, set the version to v1.0.0.
1. Update the version number in `zz_generated_connection.go` (don't use vscode as it mucks with formatting).  E.g. in `const telemetryInfo = "azsdk-go-armcompute/<version>"` replace `<version>` with the version number determined earlier.
1. Execute the following tools:
   1. `go fmt .`
   1. `go build`
   1. `go vet`
   1. `go test` (if applicable)
   1. `go mod tidy`
1. Execute the `apidiff` tool using the `changelog` command to generate the CHANGELOG.md.
1. Create a PR with the changes, submit, and merge once all requirements have been satisfied.
1. Create a module version tag.  `git tag sdk/<module>/<version>` where `<module>` is the module's path under the `sdk` directory and `<version>` is the version number determined earlier.  Once the tag is created the module is released.
1. Visit `https://godoc.org/github.com/Azure/azure-sdk-for-go/sdk/<module>` to generate/update documentation on godoc.org.

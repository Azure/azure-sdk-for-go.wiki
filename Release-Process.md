# Major Version Updates

### Update Latest Branch With Current Specs

1. Merge any auto-generated PRs that are complete
1. In SDK repo ```git checkout latest```, pull upstream to ensure it’s up-to-date, then branch from it
1. Update Gopkg.toml file with latest go-autorest then run ```dep ensure --update```
1. Update swagger_to_sdk_config.json with latest generator version (not strictly necessary but good to ensure we keep this in sync with the go-autorest version)
1. Sync latest specs repo
1. Run autorest on each config file
   1. CD to specs repo specification subdir
   1. get-childitem -recurse readme.md | foreach-object { write-host $_ ; autorest --use=@microsoft.azure/autorest.go@~2.1.99 $_ --go --multiapi --go-sdk-folder=D:\work\src\github.com\Azure\azure-sdk-for-go --use-onever }
   1. works but no parallelism so slow (~35 minutes)
   1. change this as required
1. CD to profiles subdir in SDK repo and do ```go generate ./...``` to update all the profiles
1. ```git add``` all the things, submit PR to latest branch, when CI is green merge

### Merge Latest Branch Into Master

1. Do ```git pull``` on your latest to pick up the changes you just merged
1. Do ```git checkout master```
1. Do ```git merge latest```
   1. Probably safe to take theirs for any conflicts but always verify
1. Run API diff tool to get the list of affected packages (should be all due to generator changes)
   1. Run ```apidiff packages D:\work\src\github.com\Azure\azure-sdk-for-go\services <commit from last release> <HEAD commit> > report.json```
   1. The report.json will have all the data but has to be manually picked out (needs automation)
1. Update CHANGELOG.md with updated package info
1. Update version/version.go with correct version info
1. Commit all the things then create a PR to master
1. Once PR is green push upstream
1. Create a release in github (copy the CHANGELOG info you added into the notes)
1. Once merged run the indexer tool (tools/indexer) to update godoc

# Minor Version Updates

1. Merge any auto-PRs that are ready.
1. Ensure your local master and latest branches are current.
1. Run the “picker” tool (tools/picker) to merge non-breaking changes from latest into master.
   1. picker latest master
   1. Resolve any merge conflicts ( ignore conflicts in the profiles)
   1. Due to factors explained in https://github.com/Azure/azure-sdk-for-go/issues/2148, regenerate the profiles after the picker runs.
1. Run the apidiff tool to generate a report between last release (e.g. v17.4.0) and HEAD (used to update CHANGELOG)
1. Update CHANGELOG and version/version.go as required and commit
1. Push to origin/master and create PR to upstream/master
1. Once CI is green and PR approved push to upstream/master
1. Run the indexer tool (tools/indexer) to update godocs
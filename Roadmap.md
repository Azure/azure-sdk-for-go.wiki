## General Availability

The Azure-SDK-for-Go is still being released with a `beta` tag. As discussed in our [versioning](https://github.com/Azure/azure-sdk-for-go/wiki/Versioning) documentation, we don't quite conform to [SemVer.org's recommendations](http://semver.org/spec/v2.0.0.html), and the `beta` tag is in use to denote that our SDK is not yet in General Availability. A quick acknowledgment, way too much of our code is being run in production for that kind of statement, and we're looking to get there as soon as possible with as few breaking changes as possible. In the sections immediately below, you can find the work that we feel is necessary to complete before releasing without the `beta` tag.

### Supporting Multiple API Versions
- *Expected to be included in an additive manner in v11.2.0-beta*
- *Current arm directory and all contents currently scheduled to be marked deprecated starting in v12.0.0-beta*

Today, in the [`arm` directory](https://github.com/Azure/azure-sdk-for-go/tree/c1ff18326387fa67ccc6e1b17c76e65773684227/arm), you will find a series of packages that were generated to provision Azure products. Each of these was generated to target the latest and greatest functionality exposed by Azure, and are frequently updated to continue chasing the goal of allowing people to keep using the most up-to-date functionality provided by Microsoft's Cloud.

However, in doing so, we have linked the Azure-SDK-for-Go's version number and the versions of the services that we help you target. Models that were generated to support one API Version may not work for another, in fact the only thing we know between API Versions is that there is something different. To make matters worse, new functionality isn't deployed instantaneously across regions, so some of our customers can't use our SDK out of the box. Obviously, this is a major problem that must be solved. Further more, the solution needs to be better than exposing a work-around like letting people modify headers before a request hits the wire.

To solve this problem, today in the [`dev` branch](https://github.com/Azure/azure-sdk-for-go/tree/2e898b2651b22b8d4654222a57d71da3de06729d/services), you can find a `services` directory containing code generated to support every API Version of every supported Azure service (this includes both Azure Resource Manager and Data-Plane services.) This solution allows for compile time safety, and allows for easy and safe switching between Azure API Versions by updating the import path that you target in your programs.

### Profiles
- *Expected to be included in an additive manner in v11.2.0-beta*

In a world where multiple API Versions of a service are exposed, a developer must answer the question of which version to use. Things to consider while making that decision include: what is supported in the region you're developing against, which versions of services you have tested against, and which services inter-operate well with one another at given API Versions. Making these decisions could be a tricky, or at very least annoying, path to travel. That's why we've introduced the concept of "profiles" which add a layer of indirection between a developer and the actual API Version that will be used to fulfill a request. Basically, a profile is a bundle of services at different API Versions, that are known or believed to work together. You can see a examples of these profiles introduced in [commit `09b7f75`](https://github.com/Azure/azure-sdk-for-go/commit/09b7f75d0b75dab01d5152a968422915e4cb76ce). *(Note: You will need Go 1.9 or higher to use profiles.)*

### Long Running Operations
- *Expected to be included in v12.0.0-beta*

For operations which are likely to take a while, Azure's Resource Manager begins deployment and returns information to the invoking client on where to poll for status updates. Prior to v12, functions in our SDK which invoke such long-running operations return 2 channels, one which upon success receives a representation of the created resource, and one which receives errors. Continuous polling and population of these channels takes place in a goroutine.

From v12, these functions return a future which can be manually checked for successful completion of the operation or errors. This leaves it up to the user to poll Azure or otherwise check on the original operation, with the help of the returned future.

### Adding context.Context

As you can read about [here](https://blog.golang.org/context) and [here](https://golang.org/pkg/context/), there is a now popular pattern in Go to pass a `context.Context` as the first parameter of many functions. There are some clear benefits, like allowing for easy propagation of cancellation tokens. Today's SDK does not utilize this pattern, and before we officially go GA and attempt to dramatically reduce our breaking change cadence, we would like to add this.
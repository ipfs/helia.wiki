## New features and bug fixes

Please see the [release notes](https://github.com/ipfs/helia/releases/tag/helia-v2.0.0) for the full run-down of all the new features and bug fixes in helia@2.x.x.

## Migration guide

### libp2p@0.46.x

Helia@2.0.0 ships with [libp2p@0.46.x](https://github.com/libp2p/js-libp2p/releases/tag/libp2p-v0.46.0) which has some breaking changes around how streams are closed and other properties.  It also consolidates several modules into `@libp2p/interface` and `@libp2p/interface-internal`.

Please see the [libp2p 0.46.x migration guide](https://github.com/libp2p/js-libp2p/blob/master/doc/migrations/v0.45-v0.46.md) for any changes you may need to make to your application, if any.

If you simply use the built-in libp2p instance that comes with Helia there's nothing to do!
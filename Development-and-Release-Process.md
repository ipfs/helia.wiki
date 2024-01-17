## How to build Helia

The Helia monorepo uses [aegir](https://github.com/ipfs/aegir) to automate many of the build tasks and generating API documentation.

After cloning the repo, run `npm install` followed by `npm run build`. 

## How Helia is released

On every commit to [main](https://github.com/ipfs/helia/tree/main/), the [release-please-action](https://github.com/google-github-actions/release-please-action) tries to generate a release PR. This is defined by the [`release` job](https://github.com/ipfs/helia/blob/main/.github/workflows/main.yml#L159) of the [`main`](https://github.com/ipfs/helia/blob/main/.github/workflows/main.yml) GitHub Actions workflow 

This is a special PR tagged with `autorelease: pending`. If none exists one is created.

Any outstanding unreleased commits get added to the release PR and version numbers for modules that have been touched in those commits are updated according to [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/).

### Merging the release PR 
When the release PR is merged, _release-please_ publishes the updated modules to NPM.

### Canary releases

We also publish an release candidate on every commit to allow testing pre-releases, which can be installed with `npm i helia@next` , `npm i @helia/http@next` , etc.


## How are package READMEs generated

The `README.md` files for each of the packages in the monorepo are generated from the `@packageDocumentation` in the entry point of each package, for example, the source for the [ipns README](https://github.com/ipfs/helia/blob/main/packages/ipns/README.md) is the [index.ts](https://github.com/ipfs/helia/blob/main/packages/ipns/src/index.ts). 




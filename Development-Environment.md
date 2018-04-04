The SHR tool chain is the combination of several different Node.js modules, orchestrated together in the `shr-cli` project.  For users who simply wish to invoke the tool chain, only `shr-cli` is needed, as it declares its dependencies and they can easily be installed via `yarn`.

Developers who wish to work on individual components of the tool chain, however, and to see how they work in the context of `shr-cli` will need to clone all of the individual components and "link" them together.  This page provides brief instructions on how to do so.

# Clone `shr-*` projects

We recommend you create a new folder to contain the SHR-related tools.  For this documentation, we will call that folder `standardhealth`:

```bash
mkdir ~/dev/standardhealth
```

From within the `standardhealth` folder, you should clone each of the SHR packages needed by `shr-cli` (_including_ `shr-cli`):

```bash
cd ~/dev/standardhealth
git clone 
git clone 
git clone 
git clone 
git clone 
git clone 
git clone 
git clone 
git clone 
git clone 
git clone 
git clone 
git clone 
git clone 
```


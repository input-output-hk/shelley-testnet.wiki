- [Nix for stakepool oparators](#org9852888)
  - [Problems installing software](#org79db497)
  - [What is Nix?](#org69bfb08)
  - [Dependencies visualized](#orgc649b47)
    - [SemVer Semantic versioning](#org2f5a8d7)
    - [SemVer Visualized](#orgbfdb98b)
  - [Hash versioning](#org767b99b)
    - [Benefits of Hash versioning](#orgd220e97)
  - [How does Nix avoid dependency hell?](#org6fe20e9)
    - [No Naming Collisions](#orgb29cac7)
    - [No duplicated downloads](#org37e52ee)
    - [No broken installs](#orga1bda80)
  - [Create temporary environments](#org2c1cad7)
  - [Install jormungandr using Nix](#orgfc0fbfb)
    - [Some Experiments](#org58ec9f8)
  - [How does Nix enable Rollbacks?](#org10d5409)
  - [Setting up a multiple stakepool operation](#org5b8f206)
  - [Nix disadvantages](#org02b377c)
  - [Next steps](#org228ca30)
- [Installing Nix and Shelley Testnet](#org4083d1b)
  - [Easy way](#orgdcbae05)
  - [The standard way](#orgeb187ef)
- [Setting up a Shelley self node](#org2095fdd)
  - [Sending money to a new account](#orgc45aab0)



<a id="org9852888"></a>

# Nix for stakepool oparators


<a id="org79db497"></a>

## Problems installing software

Perhaps you have found any of this problems:

-   **Dependency hell:** You installed some software and an unrelated program also stopped working.
-   **Difficult Rollbacks:** You updated your software, and discovered breaking changes. Now you want to rollback the system to the previous working version.
-   **Temporary Environments:** You would like to setup an environment to test libraries before actually committing to use it (like python env).

<div class="notes">
All this problems can be easily be avoided with Nix.

</div>


<a id="org69bfb08"></a>

## What is Nix?

![img](./images/NixLogo.png)

-   **A functional programming language:** like Haskell or F#.
-   **An operating system distribution:** like Ubuntu or Mate.
-   **Package manager:** like apt, yum or brew or chocolatey but unlike anyother it does warranty reliable packages.

<div class="notes">
In particular Nix is interesting for a Stakepool operator as a Package manager or as a distribution.

</div>


<a id="orgc649b47"></a>

## Dependencies visualized

<div class="notes">
Every software project is made with libraries, i.e. other software. Those libraries form a complex network of dependencies.

</div>

Let's look at the dependency graph for [iohk/mallet](https://npm.anvaka.com/#/view/2d/%2540iohk%252Fmallet)

**183 different dependencies**. Each one with it's own version number.

<div class="notes">
Now software dependencies are extremely important. As we know *"a chain is as strong as it's weakest link"*. In our case a software is as secure as it's most insecure dependency.

So What does the version number represent? How is it defined? Who assigns it?

All of those numbers try to follow a guideline called Semantic Versioning (SemVer)

</div>


<a id="org2f5a8d7"></a>

### SemVer Semantic versioning

Is the practice of naming packages following this convention:

**1.3.1** [Major.Minor.Patch](http://jontejada.com/blog/assets/semver02.png)

Although it's easier to remember

**1.3.1** [Breaking.Feature.Fix](http://jontejada.com/blog/assets/semver03.png)

<div class="notes">
Now all that sounds good in practice, **however** respecting the SemVer guidelines is optional and depends on the good faith of the developer.

In fact every commit can introduce breaking changes on the software and there is nothing to enforce the rules for SemVer.

Nix avoid this problem using hash versioning.

</div>


<a id="orgbfdb98b"></a>

### SemVer Visualized

![img](./images/nix_semver2.png)


<a id="org767b99b"></a>

## Hash versioning

In nix dependencies do not use the Semantic Versioning guidelines. Instead libraries are named using the hash of the binary file.

<div class="notes">


That means that instead of having a dependency tree like the one we saw for iohk/mallet

We have links between hashes.

</div>

![img](./images/nix_hashversioning.png)

All of this hashes and their packages are stored in the **/nix** directory.


<a id="orgd220e97"></a>

### Benefits of Hash versioning

A nice result of using hashes as the name has the properties packages:

-   Can't be overwritten by another app
-   Can't have the wrong version number (the version is the hash)
-   Can't be duplicated


<a id="org6fe20e9"></a>

## How does Nix avoid dependency hell?

All of this avoids dependency hell. Now if there was a new software that required a more recent version of a library. It could install it along side all the other versions since there won't be a conflict.

<div class="notes">


</div>

![img](./images/nix_new_dependency.png)


<a id="orgb29cac7"></a>

### No Naming Collisions

<div class="notes">
Even if the developers kept the same version number, but the binary was a little different hat would generate a different hash and with that it wouldn't overwrite our existing library.

</div>

![img](./images/nix_new_dependency_same_name.png)


<a id="org37e52ee"></a>

### No duplicated downloads

Nix doesn't download packages that already exist in the local computer. Even if they are used by a new software.

![img](./images/nix_no_repetead_downloads.png)


<a id="orga1bda80"></a>

### No broken installs

<div class="notes">
So when there you eliminate a package, it deletes the packages that are not used in the graph. So for example if we deleted the mallet 2.1.0 package it won't delete the packages that are used.

</div>

When deleting a package it only deletes those libraries that are not dependencies for others.

![img](./images/nix_deleted_packgaes.png)


<a id="org2c1cad7"></a>

## Create temporary environments

<div class="notes">
Sometimes you might want to test if a version of your software is compatible with a new version of a library. However you don't want to install everything, polute your system to later discover that the experiment failed.

It would be much easier to create a temporary environment where you can check the interactions between different packages.

</div>

Create a temporary environment where you could test a whole configuration before actually installing.

```bash
nix-shell $URL_OF_CONFIGURATION
```


<a id="orgfc0fbfb"></a>

## Install jormungandr using Nix

1.  Install Nix

    ```bash
    curl https://nixos.org/nix/install | sh
    ```

2.  Add IOHK binary caches

    Go to the \`jormungandr-nix\` github repository.

    <https://github.com/input-output-hk/jormungandr-nix>

    Let's add IOHK binary cache to the configuration:

    ```bash
    sudo tee <<EOF /etc/nix/nix.conf
    substituters = https://cache.nixos.org https://hydra.iohk.io
    trusted-substituters =
    trusted-public-keys = hydra.iohk.io:f/Ea+s+dFdN+3Y/G+FDgSq+a5NEWhJGzdjvKNGv0/EQ= cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY=
    EOF
    ```

3.  Start a nix-shell environment

    First let's test that we **don't have** \`jcli\` installed:

    ```bash
    jcli -V
    ```

    Copy paste the following instruction

    ```bash
    nix-shell --arg faucetAmounts "[ 100000 1234444 34556 ]" \
          --arg numberOfStakePools 2 \
          --argstr logger_output gelf \
          --argstr storage "/tmp/jormungandr-storage" \
          https://github.com/input-output-hk/jormungandr-nix/archive/32ea0bf1c78307f797b6b4587191109a3ec9a319.tar.gz
    ```

    Observe that the **shell prompt** is different.

    Now let's see if \`jcli\` is defined:

    ```bash
    jcli -V
    jcli 2.3.0
    ```

4.  Start jormungandr

    On a **new window** we will have the server running:

    ```bash
    nix-shell --arg faucetAmounts "[ 100000 1234444 34556 ]" \
          --arg numberOfStakePools 2 \
          --argstr logger_output gelf \
          --argstr storage "/tmp/jormungandr-storage" \
          https://github.com/input-output-hk/jormungandr-nix/archive/32ea0bf1c78307f797b6b4587191109a3ec9a319.tar.gz

    run-jormungandr
    ```


<a id="org58ec9f8"></a>

### Some Experiments

Let's do some experiments

1.  Check the faucet balance

    ```bash
    jcli rest v0 account get $FAUCET_ADDRESS -h  http://127.0.0.1:8443/
    ```

2.  Create a new account

    for this we are going to use a helper scripts:

    ```bash
    jcli-generate-account | tee new_account
    ```

    Take note of the new account address.

3.  Send from faucet to the new account

    ```bash
    ./faucet-send-money.sh $NEW_ACCOUNT_ADDRESS
    ```

    Let's check the balance is in zero.

    ```bash
    jcli rest v0 account get $NEW_ACCOUNT_ADDRESS -h  http://127.0.0.1:8443/
    ```

4.  Check the logs

    ```bash
    jcli rest v0 message logs -h http://127.0.0.1:8443/api
    ```

5.  Check the balances

    -   Faucet balance

        ```bash
        jcli rest v0 account get $FAUCET_ADDRESS -h  http://127.0.0.1:8443/
        ```

    -   New account balance

        ```bash
        jcli rest v0 account get $NEW_ACCOUNT_ADDRESS -h  http://127.0.0.1:8443/
        ```


<a id="org10d5409"></a>

## How does Nix enable Rollbacks?

Now sometimes you installed a new version of a software, but you discovered some defect. How can you undo your changes?

In **nix** it's very easy:

```bash
nix-env rollback
```


<a id="org5b8f206"></a>

## Setting up a multiple stakepool operation

```bash
nix-shell --arg faucetAmounts "[ 100000 1234444 34556 ]" \
        --arg numberOfStakePools 2 \
        --argstr logger_output gelf \
        --argstr storage "/tmp/jormungandr-storage" \
        https://github.com/input-output-hk/jormungandr-nix/archive/32ea0bf1c78307f797b6b4587191109a3ec9a319.tar.gz \
        --run run-jormungandr
```


<a id="org02b377c"></a>

## Nix disadvantages

-   **Small(er) package library:** Although growing daily not every package you can install with \`apt-get\` or \`yum\` is available in Nix (yet).
-   **Broken bash installation scripts:** If your package uses bash scripts as part of it's installation process they will need to be translated to nix language.
-   **No windows support:** yet, however with Windows Subsystem for Linux you can use it.


<a id="org228ca30"></a>

## Next steps

We are going to look at stakepool delegation with nix


<a id="org4083d1b"></a>

# TODO Installing Nix and Shelley Testnet

Go to the \`jormungander-nix\` github repository.

<https://github.com/input-output-hk/jormungandr-nix>


<a id="orgdcbae05"></a>

## Easy way

This way is a little hackish but gives us the fastest installation time. Because it configures the IOHK binary cache.

```bash
curl https://raw.githubusercontent.com/input-output-hk/jormungandr-nix/master/install-nix-wsl.sh | sh
```


<a id="orgeb187ef"></a>

## The standard way

First install Nix

```bash
curl https://nixos.org/nix/install | sh
```

and then we would install shelley testnet

```bash
nix-shell https://github.com/input-output-hk/jormungandr-nix/archive/32ea0bf1c78307f797b6b4587191109a3ec9a319.tar.gz
```


<a id="org2095fdd"></a>

# TODO Setting up a Shelley self node

A self node is as easy as:

```bash
nix-shell https://github.com/input-output-hk/jormungandr-nix/archive/32ea0bf1c78307f797b6b4587191109a3ec9a319.tar.gz
```


<a id="orgc45aab0"></a>

## TODO Sending money to a new account

You can use the tutorials for linux to:

-   [Send from faucet to account](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-send-money-from-the-faucet-to-an-account-address)
-   [Delegate your stake from a new account](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-delegate-from-a-new-account)

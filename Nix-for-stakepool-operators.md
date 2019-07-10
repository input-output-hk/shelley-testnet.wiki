
## Nix for stakepool oparators 


### Problems installing software 

Perhaps you have found any of this problems:

Dependency hell
: You installed some software and an unrelated program also stopped working.

Difficult Rollbacks
: You updated your software, and discovered breaking changes. Now you want to rollback the system to the previous working version.

Temporary Environments
: You would like to setup an environment to test libraries before actually committing to use it (like python env).

<div class="notes">
  <div></div>

All this problems can be easily be avoided with Nix.

</div>


### What is Nix? 



A functional programming language
: like Haskell or F#.

An operating system distribution
: like Ubuntu or Mate.

Package manager
: like apt, yum or brew or chocolatey but unlike anyother it does warranty reliable packages.

<div class="notes">
  <div></div>

In particular Nix is interesting for a Stakepool operator as a Package manager or as a distribution.

</div>


### Dependencies visualized 

<div class="notes">
  <div></div>

Every software project is made with libraries, i.e. other software.
Those libraries form a complex network of dependencies.

</div>

Let's look at the dependency graph for  [iohk/mallet](https://npm.anvaka.com/#/view/2d/%2540iohk%252Fmallet)

**183 different dependencies**.
Each one with it's own version number.

<div class="notes">
  <div></div>

Now software dependencies are extremely important.
As we know _"a chain is as strong as it's weakest link"_. In our case a software is as secure as it's most insecure dependency.

So What does the version number represent? How is it defined? Who assigns it?

All of those numbers try to follow a guideline called Semantic Versioning (SemVer)

</div>


#### SemVer Semantic versioning 

Is the practice of naming packages following this convention:

**1.3.1**
[Major.Minor.Patch](http://jontejada.com/blog/assets/semver02.png)

Although it's easier to remember

**1.3.1**
[Breaking.Feature.Fix](http://jontejada.com/blog/assets/semver03.png)

<div class="notes">
  <div></div>

Now all that sounds good in practice, **however** respecting the SemVer guidelines is optional and depends on the good faith of the developer.

In fact every commit can introduce breaking changes on the software and there is nothing to enforce the rules for SemVer.

Nix avoid this problem using hash versioning.

</div>


#### SemVer Visualized 




### Hash versioning 

In nix dependencies do not use the Semantic Versioning guidelines.
Instead libraries are named  using the hash of the binary file.

<div class="notes">
  <div></div>

That means that instead of having a dependency tree like the one we saw for iohk/mallet

We have links between hashes.

</div>



All of this hashes and their packages are stored in the **/nix** directory.


#### Benefits of Hash versioning 

A nice result of using hashes as the name has the properties packages:

-   Can't be overwritten by another app
-   Can't have the wrong version number (the version is the hash)
-   Can't be duplicated


### How does Nix avoid dependency hell? 

All of this avoids dependency hell.
Now if there was a new software that required a more recent version of a library. It could install it along side all the other versions since there won't be a conflict.

<div class="notes">
  <div></div>



</div>

```dot
digraph D {
        graph [
              bgcolor=black,
              fontname = "Electrolize",
              label="",
              labelcolor="da0000",
              fontsize = 20,
              fontcolor="#da0000",
              labelloc="t";
              size = "12,12" ];

        node[style=filled,label="",fontname="Roboto"];
        edge [color=white];

        label="Installing new software with new dependencies."

        A -> 

        A [label="981D6D80\n-iohk/mallet 2.1.0"]
        B [label="BDE5031D\n-Web3@0.20.0"]
        C [label="34B8D8CF\n-Winston@3.2.1"]
        D [label="B725FD8C\n-Winston-daily@3.9.0"]
        F [label="57970453_\n-triple.beam@1.3.0"]

        G -> H[color=red]
        G [label="337AF4735\n-NewSoftware@1.0.0",color="#da0000"]
        H [label="E4BA432CF\n-Winston-daily@3.10.0",color="#da0000"]

}
```


#### No Naming Collisions 

<div class="notes">
  <div></div>

Even if the developers kept the same version number, but the binary was a little different hat would generate a different hash and with that it wouldn't overwrite our existing library.

</div>

```dot
digraph D {
        graph [
              bgcolor=black,
              fontname = "Electrolize",
              label="",
              labelcolor="da0000",
              fontsize = 20,
              fontcolor="#da0000",
              labelloc="t";
              size = "12,12" ];

        node[style=filled,label="",fontname="Roboto"];
        edge [color=white];

        A -> 

        A [label="981D6D80\n-iohk/mallet 2.1.0"]
        B [label="BDE5031D\n-Web3@0.20.0"]
        C [label="34B8D8CF\n-Winston@3.2.1"]
        D [label="B725FD8C\n-Winston-daily@3.9.0"]
        F [label="57970453_\n-triple.beam@1.3.0"]

        G -> H[color=red]

        G [label="337AF4735\n-NewSoftware@1.0.0",color="#da0000"]
        H [label=<4DB5A8F25E<br/>-Winston-daily@<b>3.09.0</b>>,color="#da0000"]
}
```


#### No duplicated downloads 

Nix doesn't download packages that already exist in the local computer.
Even if they are used by a new software.

```dot
digraph D {
        graph [
              bgcolor=black,
              fontname = "Electrolize",
              label="",
              labelcolor="da0000",
              fontsize = 20,
              fontcolor="#da0000",
              labelloc="t";
              size = "12,12" ];

        node[style=filled,label="",fontname="Roboto"];
        edge [color=white];

        label="No duplicated downloads"
        A -> 

        A [label="981D6D80\n-iohk/mallet 2.1.0"]
        B [label="BDE5031D\n-Web3@0.20.0"]
        C [label="34B8D8CF\n-Winston@3.2.1"]
        D [label="B725FD8C\n-Winston-daily@3.9.0"]
        F [label="57970453_\n-triple.beam@1.3.0"]

        G -> [color="#da0000"]
        G [label="337AF4735\n-NewSoftware@1.0.0",style="filled",color="#da0000"]
        H [label="E4BA432CF\n-Winston-daily@3.10.0",style="filled", color="#da0000"]
}
```


#### No broken installs 

<div class="notes">
  <div></div>

So when there you eliminate a package, it deletes the packages that are not used in the graph.
So for example if we deleted the mallet 2.1.0 package it won't delete the packages that are used.

</div>

When deleting a package it only deletes those libraries that are not dependencies for others.

```dot
digraph D {
        graph [
              bgcolor=black,
              fontname = "Electrolize",
              label="",
              labelcolor="da0000",
              fontsize = 20,
              fontcolor="#da0000",
              labelloc="t";
              size = "12,12" ];

        node[style=filled,label="",fontname="Roboto"];
        edge [color=white];

        A -> 

        A [label="981D6D80\n-iohk/mallet 2.1.0", color="gray36"]
        B [label="BDE5031D\n-Web3@0.20.0"]
        C [label="34B8D8CF\n-Winston@3.2.1", color="gray36"]
        D [label="B725FD8C\n-Winston-daily@3.9.0", color="gray36"]
        F [label="57970453\n-triple.beam@1.3.0"]

        G -> [color="#da0000"]
        G [label="337AF4735\n-NewSoftware@1.0.0",color="#da0000"]
        H [label="E4BA432CF\n-Winston-daily@3.10.0",color="#da0000"]
}
```


### Create temporary environments 

<div class="notes">
  <div></div>

Sometimes you might want to test if a version of your software is compatible with a new version of a library.
However you don't want to install everything, polute your system to later discover that the experiment failed.

It would be much easier to create a temporary environment where you can check the interactions between different packages.

</div>

Create a temporary environment where you could test a whole configuration before actually installing.

```bash
nix-shell $URL_OF_CONFIGURATION
```


### Install jormungandr using Nix 

-    Install Nix

    ```bash
    curl https://nixos.org/nix/install | sh
    ```

-    Add IOHK binary caches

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

-    Start a nix-shell environment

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

-    Start jormungandr

    On a **new window** we will have the server running:

    ```bash
    nix-shell --arg faucetAmounts "[ 100000 1234444 34556 ]" \
          --arg numberOfStakePools 2 \
          --argstr logger_output gelf \
          --argstr storage "/tmp/jormungandr-storage" \
          https://github.com/input-output-hk/jormungandr-nix/archive/32ea0bf1c78307f797b6b4587191109a3ec9a319.tar.gz

    run-jormungandr
    ```


#### Some Experiments 

Let's do some experiments

-    Check the faucet balance

    ```bash
    jcli rest v0 account get $FAUCET_ADDRESS -h  http://127.0.0.1:8443/
    ```

-    Create a new account

    for this we are going to use a helper scripts:

    ```bash
    jcli-generate-account | tee new_account
    ```

    Take note of the new account address.

-    Send from faucet to the new account

    ```bash
    ./faucet-send-money.sh $NEW_ACCOUNT_ADDRESS
    ```

    Let's check the balance is in zero.

    ```bash
    jcli rest v0 account get $NEW_ACCOUNT_ADDRESS -h  http://127.0.0.1:8443/
    ```

-    Check the logs

    ```bash
    jcli rest v0 message logs -h http://127.0.0.1:8443/api
    ```

-    Check the balances

    -   Faucet balance

        ```bash
        jcli rest v0 account get $FAUCET_ADDRESS -h  http://127.0.0.1:8443/
        ```

    -   New account balance

        ```bash
        jcli rest v0 account get $NEW_ACCOUNT_ADDRESS -h  http://127.0.0.1:8443/
        ```


### How does Nix enable Rollbacks? 

Now sometimes you installed a new version of a software, but you discovered some defect.
How can you undo your changes?

In **nix** it's very easy:

```bash
nix-env rollback
```


### Setting up a multiple stakepool operation 

```bash
nix-shell --arg faucetAmounts "[ 100000 1234444 34556 ]" \
        --arg numberOfStakePools 2 \
        --argstr logger_output gelf \
        --argstr storage "/tmp/jormungandr-storage" \
        https://github.com/input-output-hk/jormungandr-nix/archive/32ea0bf1c78307f797b6b4587191109a3ec9a319.tar.gz \
        --run run-jormungandr
```


### Nix disadvantages 

Small(er) package library
: Although growing daily not every package you can install with \`apt-get\` or \`yum\` is available in Nix (yet).

Broken bash installation scripts
: If your package uses bash scripts as part of it's installation process they will need to be translated to nix language.

No windows support
: yet, however with Windows Subsystem for Linux you can use it.


### Next steps 

We are going to look at stakepool delegation with nix


## <span class="org-todo todo TODO">TODO</span> Installing Nix and Shelley Testnet 

Go to the \`jormungander-nix\` github repository.

<https://github.com/input-output-hk/jormungandr-nix>


### Easy way 

This way is a little hackish but gives us the fastest installation time.
Because it configures the IOHK binary cache.

```bash
curl https://raw.githubusercontent.com/input-output-hk/jormungandr-nix/master/install-nix-wsl.sh | sh
```


### The standard way 

First install Nix

```bash
curl https://nixos.org/nix/install | sh
```

and then we would install shelley testnet

```bash
nix-shell https://github.com/input-output-hk/jormungandr-nix/archive/32ea0bf1c78307f797b6b4587191109a3ec9a319.tar.gz
```


## <span class="org-todo todo TODO">TODO</span> Setting up a Shelley self node 

A self node is as easy as:

```bash
nix-shell https://github.com/input-output-hk/jormungandr-nix/archive/32ea0bf1c78307f797b6b4587191109a3ec9a319.tar.gz
```


### <span class="org-todo todo TODO">TODO</span> Sending money to a new account 

You can use the tutorials for linux to:

-   [Send from faucet to account](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-send-money-from-the-faucet-to-an-account-address)
-   [Delegate your stake from a new account](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-delegate-from-a-new-account)

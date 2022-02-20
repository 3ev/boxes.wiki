#### Adding your SSH Key to GitHub

In order to access GitHub using your account, you'll need to ensure you've added your SSH key. See the [GitHub guide](https://help.github.com/articles/generating-ssh-keys/#step-4-add-your-ssh-key-to-your-account) for information on how to do this.

#### Important

You'll need to ensure that the SSH keys you use to access GitHub are added to to ssh-agent before provisioning a box, otherwise you may get errors when running provisioning scripts that download libraries from GitHub. Assuming you're SSH key is named `id_rsa`, you just need to run:

```sh
$ ssh-add ~/.ssh/id_rsa
```

on your host machine. You should only need to do this once, but to be safe you can always check if your keys are loaded before provisioning with:

```sh
$ ssh-add -l
```
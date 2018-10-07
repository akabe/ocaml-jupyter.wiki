## Permission denied: ~/.local or ~/.jupyter

Error like the following message when saving OCaml notebooks:

```
Unexpected error while saving file: Untitled.ipynb [Errno 13] Permission denied: '<YOUR_HOME_DIR>/.local/share/jupyter/notebook_secret'
```

In this case, Jupyter or the OCaml kernel cannot access `~/.local` and/or `~/.jupyter` because of different ownership or insufficient permission. You need to change the owner:

```console
$ sudo chown -R YOUR_USERNAME ~/.local ~/.jupyter
```

or add permission:

```console
$ sudo chmod -R 777 ~/.local ~/.jupyter
```
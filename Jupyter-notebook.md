Instructions for launching Jupyter notebook (NB) from cluster. It's not recommended launching from the `login` nodes, generally NB should be launched from either `app` nodes or compute nodes. These instructions is for Mac users.

# Some basic concepts
* Your Mac can only directly connect to the login nodes, but not app or compute node.
* If you want to launch NB from app nodes or computes nodes, you have to setup connections between your Mac and the login node (forward tunnel), as well as between the login node and the app/compute node (reverse tunnel).
* Use `screen` or `tmux` when you launch `jupyter-notebook`, so that your sessions won't get lost.
* **!!IMPORTANT!! Don't forget to kill your screen session before you kill your job, otherwise it'll become a zombie process. **
* Please setup your own port number, as well as SSL credentials (see below).

# Setups
* Start by creating a jupyter config file (~/.jupyter/jupyter_notebook_config.py) if one doesn't already exist using:
```
jupyter notebook --generate-config
```
* Create SSL credentials using:
```
openssl req -x509 -nodes -days 365 -newkey rsa:1024 -keyout ~/.jupyter/mycert.key -out ~/.jupyter/mycert.pem
```
* Next, open Python and use the following to generate a password:
```
In [1]: from notebook.auth import passwd
In [2]: passwd()
Enter password:
Verify password:
Out[2]: 'sha1:14488ced102d:c675686a6f3ff455a355cfc2a6faa75683744a89'
```
* Open the jupyter config file (~/.jupyter/jupyter_notebook_config.py), and make the following changes:
1. `c.NotebookApp.ip = '0.0.0.0'`.
2. `c.NotebookApp.port = 7700` (__replacing 7700 with a new, unused port number__).
3. `c.NotebookApp.open_browser = False`.
4. `c.NotebookApp.password = u'sha1:14488ced102d:c675686a6f3ff455a355cfc2a6faa75683744a89'` (__replacing with your hash from above__).
5. `c.NotebookApp.certfile = u'/users/<username>/.jupyter/mycert.pem'` (__replacing username with your username__).
6. `c.NotebookApp.keyfile = u'/users/<username>/.jupyter/mycert.key'` (__replacing username with your username__).


# Launch NB from app / compute node (example)
1. From sug-login1 to log on to app node `ssh sug-app1`, or submit an interactive job from login node `qsub -I` (Note: if you want to keep the interactive job alive, you have to use `tmux` to create a session on the login node before submitting job. You can't use `screen`, because you'll need `screen` inside the compute node)
2. Within app / compute node, create a `screen` to launch NB `jupyter-notebook` (or jupyter lab), this gives you the NB url
3. Create another `screen` `Ctrl+a c` to setup reverse tunnel `ssh -NR 7700:localhost:7700 sug-login1` (has to be the same login node as in step 5 below. Also use your own port number)
4. Detach `Ctrl+a d`
5. From your Mac, setup forward tunnel `ssh -NL 7700:localhost:7700 <username>@sug-login1.hgsc.bcm.edu` (has to be the same login node as in step 3 above)
6. Now you can access your NB at https://localhost:7700 (use your own port number, of course). Note that you need to use **https** and a password to access your notebooks over the web.
7. Run notebook forever for free (**!!! Warning !!! you do not see this trick from here**). After you setup everything and make sure it's up and running, you can just simply kill your job, that's it! The only thing you need to do is after you lose internet connection, you have to redo the forward tunnel from your local computer, but your work still exist and running on the compute node. (!!! Important !!! Please remember which node you launch your notebook, because in case you accidentally kill your notebook from a terminal on the notebook, you have to log back to that __specific compute node__ in order to deactivate / recycle your port id, and it's not fun to try to figure out where you've launched your notebook if you lose track)
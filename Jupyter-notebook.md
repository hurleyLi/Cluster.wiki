Instructions for launching Jupyter notebook (NB) from cluster. It's not recommended launching from the `login` nodes, unless it's really trivial work. Generally NB should be launched from either `app` nodes or compute nodes. These instructions is for Mac users.

# Some basic concepts
* Your Mac can only directly connect to the login nodes, but not app or compute node.
* If you want to launch NB from app nodes or computes nodes, you have to setup connections between your Mac and the login node (forward tunnel), as well as between the login node and the app/compute node (reverse tunnel).
* Use `screen` or `tmux` when you launch `jupyter-notebook`, so that your sessions won't get lost.
* **!!IMPORTANT!! Don't forget to kill your screen session before you kill your job, otherwise it'll become a zombie process. **
* Recommend to setup your own port number, so that you don't have to check whether the default port (8888) is available, as well as SSL credentials (see below).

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
2. `c.NotebookApp.port = 7700` (replacing 7700 with a new, unused port number).
3. `c.NotebookApp.open_browser = False`.
4. `c.NotebookApp.password = u'sha1:14488ced102d:c675686a6f3ff455a355cfc2a6faa75683744a89'` (replacing with your hash from above).
5. `c.NotebookApp.certfile = u'/users/username/.jupyter/mycert.pem'` (replacing username with your username).
6. `c.NotebookApp.keyfile = u'/users/username/.jupyter/mycert.key'` (replacing username with your username).

# Launch NB from login node (not recommended)
1. You should now be able to launch your NB with `jupyter-notebook`, and get a url with your private port number (e.g. https://localhost:7700/).
2. In order to access the NB, open a new terminal window on your Mac to set up a forward tunnel 
```
ssh -NL 7700:localhost:7700 username@sug-login1.hgsc.bcm.edu
```
Replacing 7700 and username with your own port number and username. The login node (i.e. login1) has to be the login node where you launch NB. You have to keep this window alive to have access to NB. But your NB won't be killed when you close this terminal window -- you just lose the access.

3. Now you can access your NB at https://localhost:7700 (replacing 7700 with your own port number). Note that you need to use **https** and a password to access your notebooks over the web.
4. An alternative way is to launch your login node with `ssh -L 7700:localhost:7700 username@sug-login1.hgsc.bcm.edu` (without -N) and directly launch NB from there, if you are sure your port is not occupied.

# Launch NB from app / compute node (example)
1. From sug-login1 to log on to app node `ssh sug-app1`, or submit an interactive job from login node `qsub -I` (a little trick: if you want to keep the interactive job alive, you have to use `tmux` to create a session on the login node before submitting job. You can't use `screen`, because you need to use `screen` inside the compute node)
2. Within app / compute node, create a `screen` to launch NB `jupyter-notebook`, this gives you the NB url
3. Create another `screen` `Ctrl+a c` to setup reverse tunnel `ssh -NR 7700:localhost:7700 sug-login1` (has to be the same login node where as in step 5 below)
4. Detach `Ctrl+a d`
5. From your Mac, setup forward tunnel `ssh -NL 7700:localhost:7700 username@sug-login1.hgsc.bcm.edu`
6. Now you can access your NB at https://localhost:7700
7. Run notebook forever for free (**!!! Warning !!! you do not see this trick from here**). After you setup everything and make sure it's up and running, you can just simply kill your job, that's it! The only thing you need to do is after you lose internet connection, you have to redo the forward tunnel from your local computer, but your work still exist and running on the compute node. (!!! Important !!! It's always good to remember which node you launch your notebook, because in case you accidentally kill your notebook from a terminal on the notebook, you have to log back to that specific compute node in order to deactivate / recycle your port id, and it's not fun to try to figure out where you've launched your notebook if you lose track)
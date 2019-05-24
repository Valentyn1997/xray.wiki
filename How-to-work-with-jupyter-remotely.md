Step by step process (mac)

(Only change italic stuff with your credits)

1. Open terminal
2. Jupyter is already installed both machines? Most probably yes.
3. Connect to your remote account using local terminal:  
**ssh *hitansh*@10.195.1.56 -i *~/.ssh/hitansh***
4. After connecting: type this remotely:  
**jupyter notebook --no-browser --port=8889**
5. Keep that terminal running.
6. Open new local terminal.
7. Connect as in step 3
8. Type:  
**jupyter notebook list**
9. Copy the token
10. Open another local terminal
11. Type locally:  
**ssh -N -f -L localhost:8888:localhost:8889 *hitansh*@10.195.1.56 -i *~/.ssh/hitansh***
12. Visit [localhost:8889](localhost:8889) locally on browser
13. Paste the token that you copied in step 9

Ref: https://amber-md.github.io/pytraj/latest/tutorials/remote_jupyter_notebook
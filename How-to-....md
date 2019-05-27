## ... work with jupyter remotely
Step by step process Mac/Windows:

(Only change \*stuff\* with your credits)

1. Open terminal
2. Jupyter is already installed both machines? Most probably yes.
3. Connect to your remote account using local terminal:  
`ssh *hitansh*@10.195.1.56 -i *~/.ssh/hitansh`
4. After connecting: type this remotely:  
`jupyter notebook --no-browser --port=8889`
5. Keep that terminal running.
6. Open new local terminal.
7. Connect as in step 3
8. Type:  
`jupyter notebook list`
9. Copy the token
10. Open another local terminal
11. Type locally:  
`ssh -N -f -L localhost:8889:localhost:8889 *hitansh*@10.195.1.56 -i *~/.ssh/hitansh`
12. Visit [localhost:8889](localhost:8889) locally on browser
13. Paste the token that you copied in step 9

Ref: https://amber-md.github.io/pytraj/latest/tutorials/remote_jupyter_notebook

## ... work with mlflow remotely

Step by Step process for Mac/Windows:

1. Open terminal locally
2. Connect to remote
3. Type this if not already installed (on remote): `pip3 install mlflow`
4. `cd xray/src/models` (this folder should contain **mlruns** folder)
5. `mlflow ui`

Do not close this.

6. Now open local terminal
7. locally type this: (change `<username>` stuff with your credits)
`ssh -N -f -L localhost:8892:localhost:5000 <username>@10.195.1.56 -i *~/.ssh/id_rsa`
8. Visit [localhost:8892](localhost:8892)

Ref: https://www.mlflow.org/docs/latest/tutorial.html
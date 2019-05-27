Step by Step process for Mac/Windows:

1. Open terminal locally
2. Connect to remote
3. Type this if not already installed (on remote): **pip3 install mlflow**
4. `cd xray/src/models` (this folder should contain mlruns folder)
5. **mlflow ui**


Do not close this.


6. Now open local terminal
7. locally type this: (change `<username>` stuff with your credits)
`ssh -N -f -L localhost:8892:localhost:5000 <username>@10.195.1.56 -i *~/.ssh/id_rsa`
8. Visit [localhost:8892](localhost:8892)

Ref: https://www.mlflow.org/docs/latest/tutorial.html

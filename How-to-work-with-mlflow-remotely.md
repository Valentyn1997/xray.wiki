Step by Step process for mac:

1. Open terminal locally
2. Connect to remote
3. Type this if not already installed: **pip3 install mlflow**
4. After installation, type: **git clone https://github.com/mlflow/mlflow**
5. *cd mlflow/examples/sklearn_elasticnet_wine/*
6. **python3 train.py &**
7. **mlflow ui**


Do not close this.


8. Now open another terminal
9. locally type this: (change italic stuff with your credits)
**ssh -N -f -L localhost:8892:localhost:5000 *hitansh*@10.195.1.56 -i *~/.ssh/hitansh***
10. Visit [localhost:8892](localhost:8892)

Ref: https://www.mlflow.org/docs/latest/tutorial.html

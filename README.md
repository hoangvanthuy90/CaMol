This is the guidelines to run our proposed model, named CaMol.

## Reproducibility

### Datasets 

We conducted experiments across on six widely used few-shot molecular property prediction datasets from MoleculeNet: Tox21, SIDER, MUV, ToxCast, PCBA, and ClinTox.
For the pre-trained encoder, we adopt S-CGIB as the backbone encoder.

### Requirements and Environment Setup

The source code was developed in Python 3.8.8. CaMol is built using Torch-geometric 2.3.1 and DGL 1.1.0. Please refer to the official websites for installation and setup.
All the requirements are included in the ```environment.yml``` file.

```
# Conda installation

# Install python environment

conda env create -f environment.yml 
```

#### How to run the CaMol on few-shot molecular property prediction
```
# Use the following command to run the few-shot tasks, the model performance will be sent to the command console.
python exp_moleculeSTCT_p.py --dataset Tox21 --num_eposides 3000 --num_query 10 --k_shot 5 --device cuda:0

```

### Hyperparameters

The following options can be passed to the below commands for fine-tuning the model:

```--device:``` The GPU id. For example: ```--device 0```.

```--dataset:``` The downstream dataset. For example: ```--dataset Tox21```

```--k_shot:``` The number of support samples. For example: ```--k_shot 5```

```--num_eposides:``` The number of eposides for training. For example: ```--num_eposides 3000```

```--num_query:``` The number of query samples. For example: ```--num_query 10```

```--hidden_dim:``` The dimension of hidden vectors. For example: ```--hidden_dim 64```

```--lr_inner:``` The learning rate of inner optimization. For example: ```--lr_inner 0.05```

```--lr_outer:``` The learning rate of meta optimization. For example: ```--lr_outer 0.001```

```--norm:``` The use of batch normalization. For example: ```--norm 1```

```
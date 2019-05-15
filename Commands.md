# Google Cloud compute engine VM
To turn on neural portrait vm: `gcloud compute instances start neural-portrait-gpu-vm`

To turn off neural portrait vm: `gcloud compute instances stop neural-portrait-gpu-vm`

To ssh into neural portrait vm: `gcloud compute --project "neural-portrait" ssh --zone "us-west1-b" "neural-portrait-gpu-vm"`


# Virtual Environments
Make sure you are in `/home/gcloud/`

To create a new virtual env: `conda create -n [name] python=3.7 anaconda`

To open neural-portrait's virtual env: `conda activate npenv`

To deactivate neural-portrait's virtual env: `conda deactivate`
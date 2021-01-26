raidar documentation
Requirements

python 3.x virtualenv awscli
configure AWS cli

    aws configure

    follow the prompts and you will be set

RAIDAR API

    Create your Virtual Environment

    python3 -m venv raidar

    start your python virtual env

    source raidar/bin/activate

    install third-party packages

    pip install -r requirements.txt

    running the application locally

    python run.py

deploying the application

    zappa deploy <dev | production>

for RAIDAR as it is today, we do not need to re-deploy this application, we just need to update it
update application

    zappa update <dev | production>


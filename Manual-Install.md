# Manual Installation Instructions for FEVER 

Create a virtual environment for FEVER with Python 3.6 and activate it. 

    conda create -n fever python=3.6
    source activate fever

Manually Install PyTorch (version 3) (different distributions should follow instructions from [pytorch.org](http://pytorch.org/))

    conda install pytorch=0.3.1 torchvision -c pytorch

Clone the repository

    git clone https://github.com/sheffieldnlp/fever-baselines
    cd fever-baselines

Install requirements (run `export LANG=C.UTF-8` if installation of DrQA fails)

    pip install -r requirements.txt


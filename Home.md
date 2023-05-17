# API Serveless usando AWS Lambda e AWS API Gateway

## Passo 1: Instalar e configurar AWS CLI

Instalar AWS CLI:
<pre>
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
</pre>

Configurar AWS CLI usando as credencias disponibilizadas no ambiente do [AWS Academy](https://www.awsacademy.com/LMS_Login).

<pre>
aws configure
</pre>

## Passo 2: Instalar AWS SAM CLI

<pre>
curl -LO "https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-linux-x86_64.zip" 
unzip aws-sam-cli-linux-x86_64.zip -d sam-installation
sudo ./sam-installation/install
sam --version
</pre>

[Instalação no macOS](https://docs.aws.amazon.com/pt_br/serverless-application-model/latest/developerguide/serverless-sam-cli-install-mac.html).

## Passo 3: Implantar AWS Lambda e AWS API Gateway via SAM

<pre>
git clone https://github.com/mvneves/aws-lambda-python-example
cd aws-lambda-python-example
sam build
sam deploy --guided
</pre>

Utilizar as seguintes respostas para as perguntas do comando sam deploy:
<pre>
Setting default arguments for 'sam deploy'
=========================================
Stack Name [sam-app]: 
AWS Region [us-east-1]: 
Parameter StackTagName []: 
Parameter EnvironmentTagName []: 
Parameter EnvironmentAPIGatewayStageName []: 
#Shows you resources changes to be deployed and require a 'Y' to initiate deploy
Confirm changes before deploy [y/N]: y
#SAM needs permission to be able to create roles to connect to the resources in your template
Allow SAM CLI IAM role creation [Y/n]: n
Capabilities [['CAPABILITY_IAM']]: 
#Preserves the state of previously provisioned resources when an operation fails
Disable rollback [y/N]: y
getWelcomePage may not have authorization defined, Is this okay? [y/N]: y
Save arguments to configuration file [Y/n]: 
SAM configuration file [samconfig.toml]: 
SAM configuration environment [default]:
</pre>

Acessar a interface do serviço [AWS CloudFormation](https://us-east-1.console.aws.amazon.com/cloudformation/) para acompanhar a implantação da aplicação.

Após a implantação, acessar a interface do serviço [AWS API Gateway](https://us-east-1.console.aws.amazon.com/apigateway) para descobrir a URL da API implantada.

## Passo 4 (Opcional): Criar um novo endpoint para a API

Analisar o código do projeto e criar uma nova chamada para a API.

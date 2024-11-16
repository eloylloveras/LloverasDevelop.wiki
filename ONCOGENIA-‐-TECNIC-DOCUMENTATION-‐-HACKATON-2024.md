> Created by @ONCOGENIA group // Hospital General de Granollers - 16/11/2024


## SUMMARY

This document explains how to set up a the _**Optimizing Precision Oncology in the Clinic Comprehensive Cancer Center with Generative AI**_ challenge proposed in the Event using Amazon Web Server (AWS) Services with a RAG structure.


We will need to set up the following services:

* **_Amazon S3 bucket_** (Knowledge Files Directory)
* **_Bedrock Knowledge Base_** (Knowledge Base from an S3 Bucket)
* **_AI Models from Bedrock_** ([Anthropic Claude 3.5 Sonnet V2](https://us-west-2.console.aws.amazon.com/bedrock/home?region=us-west-2#/providers?model=anthropic.claude-3-5-sonnet-20241022-v2:0) and [Cohere Embed Multilingual v3](https://us-west-2.console.aws.amazon.com/bedrock/home?region=us-west-2#/providers?model=cohere.embed-multilingual-v3))
* **_CloudWatch_** (Logs to have a register of all Data asked,generated... to the AI models )
* **_SageMaker_** (JupyterLab, programming-environment. (We willset up a Python 3.12 kernel, the default version is 3.10))

<br>










> [!TIP]
> Links d'ajuda pel desenvolupador: <br> &emsp; Docs: https://docs.google.com/document/d/1Fi4HMHCODCWg_0cEiI9tFd-iYiySBT6Ft2TkvWI38gg/edit?usp=sharing 


> [!IMPORTANT]
> NECESITAREM TENIR: <BR>      Aplicatiu <BR>      Documentació de l'Aplicatiu (estarà tot centralitzat en un GitHub)<BR>      Guidelines de compliment documentades. Informes que detallin quines mesures de seguretat s'han implementat, auditories de l'aplicació d'aquestes i registres que l'equip té la formació necessària (Documentades en el GitHub) <BR>      Documentar una prevenció de riscos<BR> <BR>      Presentació del Projecte<BR>

> [!CAUTION]
> Coses a tenir en compte: <BR>      Si l'usuari parla amb la IA, s'ha d'informar a aquest que està parlant amb una IA per complir amb la llei de **Transparència de la EU AI Act** <BR>      L'Aplicatiu tindrà una validació final humana al 100% per complir amb la llei **EU AI Act de Supervisió Humana** . <BR>      S'han de documentar les fases de proves (totes documentades) per poder complir amb **l'Avaluació i Mitigació de Riscos de la EU AI Act** <BR>      S'han de guardar logs (segons la **ISO 27001** entre 1 i 3 anys) <BR>      Informar els usuaris que les seves dades seran retingudes per complir amb la llei de **GDPR Europea** <BR>      Sistemes IA d'alt risc com ara una aplicació mèdica han de tenir un registre clar de les seves decisions, models i dades utilitzades per al seu entrenament per complir amb la llei **Traçabilitat i emmagatzematge de dades de la EU AI Act**.






<div align="center"><img src="https://github.com/user-attachments/assets/d6dae202-f422-42e4-9dd7-f44364692511" width="500" height="500"/></div>



<br>

***

> [!NOTE]  
> When Creating the Amazon Web Service Account, **SAVE** the **aws_access_key_id** and **aws_secret_access_key**

> [!CAUTION]
> **Titan Text Embedding V2** is available in **ca-central-1** while **Llama-3-8B-Instruct** is available in **eu-west-2**, we will activate the Llama3 in the EU server and then we change to CA where we're going to work. 
>  (The _Models Regions_ page states that Titan is available in EU , but it does not currently work there.  WEB: https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html)

> [!IMPORTANT]  
> We are gona work in CA servers, just acivate Llama3 model in EU-WEST-2 (LONDON) and change to CA-CENTRAL-1 (CANADA)

> [!WARNING]  
> Some of the libraries from LangChain that we are gonna use are deprecated or will be deprecated soon, recommend to check new versions. 


## SUMMARY

This document explains how to set up a *Retrieval-Augmented Generation (RAG) system with conversational memory and knowledge from documents* using Amazon Web Services.


We will need to set up the following services:

* **_Amazon S3 bucket_** (we will upload the files here)
* **_Bedrock Knowledge Base_** (Create a Knowledge base from an S3 Bucket)
* **_AI Models from Bedrock_** (Llama and Titan)
* **_CloudWatch_** (Logs)
* **_SageMaker_** (JupyterLab, programming-environment. (We willset up a Python 3.12 kernel, the default version is 3.1))

<br>


We will use **_LangChain_** library with **_Python_** to integrate all these services together.

Specially: 
* from **langchain.chains** import **ConversationalRetrievalChain**
* from **langchain_aws** import **BedrockLLM, ChatBedrock, AmazonKnowledgeBasesRetriever**
* from **langchain.memory** import **ConversationBufferMemory**
<br>

***

## SETTING UP THE ENVIRONMENT

### USERS 
> [!IMPORTANT] 
> **Amazon Bedrock** must have the following permissions {_**Admin Access**_, **_Amazon Bedrock Full Access_**, **_IAMFull Access_**, **_S3 Full Access_**, **_Security Policy Full Access_** }

> [!IMPORTANT] 
> **Amazon Bedrock** must have password

* ROOT
* AmazonBedrock  

### GROUPS

* BEDROCK { With a AmazonBedrockFullAccess Policy}

### ROLES
> [!NOTE]  
> This role will be created "Automatically" creating the Knlowledge Base, my recommendation is to change the default name for a customize one. 

* {type of knowledge}KnowledgeBaseRole

<br>
<br>

***

## SETTING UP THE SERVICES 
> [!IMPORTANT]  
> All this services will be create this in the **ca-central-1**

### CLOUDWATCH LOGS 
{ IN DEVELOPMENT }

<br>


### S3 BCUKET 
> [!IMPORTANT]  
> Need to **LOG IN** with **AmazonBedrock** user to configure this service , we can't do it with root. 

* Go to Amazon S3 and create a Bucket, let all the configuration by default.  [I named it: **_knowledgerepositorybucket_**]

<br>

### BEDROCK KNOWLEDGE BASE 
> [!IMPORTANT]  
> Need to **LOG IN** with **AmazonBedrock** user to configure this service , we can't do it with root. 

* Go to Amazon Bedrock
* Go to 'Knowledge Bases' in 'Builder tools' left menu
* Create Knowledge Base:
<br> 1. Name it. (I named it: **_medicalknolwedgebase_**)
<br> 2. IAM permissions, Create and use a new service Role, named if you want. (I named it **_MedicalBedrockKnowledgeBaseRole_**) (it give us perm to use Titan Text V2)
<br> 3. Choose data source , Amazon S3 
<br> 4. Add Logs, To Amazon Watch Logs, select the previous created Logs
<br> 5. Data Source , named if you want (I name it *DataSourceMedicalKnowledgeBase01*) 
<br> 6. S3 URI, here we select the previous Bucket created: st3://**knowledgerepositorybucket**
<br> 7. Select Titan Text Embedding v2 (We need previous acces to this model)
<br> 8. Check And Crete. (If AmazonBedrock have all his permissions correctly, in a few minutes it will successfully create the Knowledge Base. )

<br>
<br>

### SAGEMAKER
> [!WARNING]  
> JupyterLab 3 notebooks on SageMaker Studio Classic will reach end of support on December 31, 2024. (54 days, 14 hours, 20 minutes)
We will automatically migrate all accounts to the new Studio experience, featuring JupyterLab 4-based notebooks, in phased rollouts before this date. You can manually migrate to the new Studio before this date and take advantage of the updated features. Your EFS data will automatically be available in the new Studio.

> [!IMPORTANT]  
> *RELOGIN with ROOT account*

* Go to Amazon SageMaker
* Navigate to *Notebooks* in Applications and IDEs
* Create a Notebook Instance.
<br> 1. Named it if you want. (I named it **_BedrockDevelopment_**)
<br> 2. Let all the other by default.
<br> 3. Create button.
* Once created, in the Notebook Instances page, click on 'Open JupyterLab'
<br> 1. Open a Terminal 
<br> 2. Follow these commands: 

```console
sh-4.2$ conda create -n python3.12_env python=3.12
sh-4.2$ source activate python3.12_env
(python3.12_env) sh-4.2$ pip install ipykernel
(python3.12_env) sh-4.2$ python -m ipykernel install --user --name python3.12_env --dispaly-name "Python3.12"

```
<br> 3. When creating a Jupyter Notebook we will select the Python3.12 kernel .
<br> 4. Install the necessary libraries *_boto3_* , *_langchain_* , *_langchain_aws_*

<br> 
<br>

***



## CODE 

> [!NOTE]  
> Check this page to know where to get the KEYS: https://www.msp360.com/resources/blog/how-to-find-your-aws-access-key-id-and-secret-access-key/

1 . We need to go to our Amazon Web Service Account and get the following data:
 * AWS Access Key ID
 * AWS Secret Access Key
 * Knowledge Base ID


```python 
import boto3
from langchain.chains import ConversationalRetrievalChain
from langchain_aws import BedrockLLM, ChatBedrock, AmazonKnowledgeBasesRetriever
from langchain.memory import ConversationBufferMemory

# Configuración de la sesión AWS
session = boto3.Session(
    aws_access_key_id='ACCES_KEY_ID',
    aws_secret_access_key='SECRET_KEY_ID',
    region_name='eu-west-2'  # Cambia a la región en la que está el modelo
)


bedrock_client = session.client(service_name='bedrock-runtime')

# Configuración del modelo LLM
llm = BedrockLLM(model_id='meta.llama3-8b-instruct-v1:0', client=bedrock_client)

# Configuración del recuperador de información
retriever = AmazonKnowledgeBasesRetriever(
    knowledge_base_id="KNOWLEDHGE_ID",
    retrieval_config={"vectorSearchConfiguration": {"numberOfResults": 4}},
)

# Configuración de la memoria conversacional
memory = ConversationBufferMemory(memory_key="chat_history", return_messages=True)

# Creación del chain conversacional con recuperación utilizando from_llm
conversation = ConversationalRetrievalChain.from_llm(
    llm=llm,
    retriever=retriever,
    memory=memory,
    verbose=False,
)

# PREGUNTAR DIRECTAMENTE 

prompt="Que pilar, Habla sobre la medicina?"

prompt_template = f"""
    <|begin_of_text|>
        <|start_header_id|>system<|end_header_id|>Eres una IA para ayudar a recopilar informacion de la base de datos de informacion<|eot_id|>
        <|start_header_id|>user<|end_header_id|>{prompt}<|eot_id|>
        <|start_header_id|>assistant<|end_header_id|>
        """

resultado = conversation.invoke(prompt_template)
respuesta = resultado['answer']


# CHAT 

# Bucle para un chat constante
while True:
    # Entrada del usuario
    prompt = input("Usuario: ")
    if prompt.lower() in ["salir", "exit", "quit"]:
        print("Chat terminado.")
        break

    # Formateo del prompt_template
    prompt_template = f"""
    <|begin_of_text|>
        <|start_header_id|>system<|end_header_id|>Eres una IA para ayudar a recopilar informacion de la base de datos de informacion<|eot_id|>
        <|start_header_id|>user<|end_header_id|>{prompt}<|eot_id|>
        <|start_header_id|>assistant<|end_header_id|>
    """

    # Generación de la respuesta
    resultado = conversation.invoke(prompt_template)
    respuesta = resultado['answer']

    # Mostrar la respuesta
    print(f"IA: {respuesta}")
```
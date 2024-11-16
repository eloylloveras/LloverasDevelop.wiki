> Created by @ONCOGENIA group // Hospital General de Granollers - 16/11/2024


> [!IMPORTANT]
> All documents related to this documentation are uploaded here: [insert-link-results-folder-from-amazon]. <br>
> Our application has been programmed and validated following the legal requeriments documented on EUAIACTComplianceAndPolicyRecomendations. 


## 


<div align="center"><img src="https://github.com/user-attachments/assets/d6dae202-f422-42e4-9dd7-f44364692511" width="500" height="500"/></div>

<br>


## SUMMARY

This document explains how to set up a the _**Optimizing Precision Oncology in the Clinic Comprehensive Cancer Center with Generative AI**_ challenge proposed in the Event using Amazon Web Server (AWS) Services with a RAG structure.

The project is divided in 3 phases given a patientID:
1. **PHASE1:** Consist in getting a summary from the clinic notes. (We will get the summary in XML format for his easiest treatment)
2. **PHASE2:** With the data of the summary we obtain the cancer subtype and the stage and we propose a treatment based on European Guidlines EOMO plus we generate recomendations based on the Special Situations Guidlines.
3. **PHASE3:** With clinical trials obtained as a JSON from the Website Clinical Trials.gov (https://clinicaltrials.gov/) and the summary obtainend in phase1 we will get a list of possible trials based on the patient. 

<br>

The Phases are structured by the following: 
* Prompt Template 
* Generic Method to comunicate to the model provided with his Phase correspondant Bedrock Knowledge Base ID
* Answer 

<br>

We will use the following services from Amazon Web Services:

* **_Amazon S3 bucket_** (Knowledge Files Directory)
* **_Bedrock Knowledge Base_** (Knowledge Base from an S3 Bucket)
* **_AI Models from Bedrock_** ([Anthropic Claude 3.5 Sonnet V2](https://us-west-2.console.aws.amazon.com/bedrock/home?region=us-west-2#/providers?model=anthropic.claude-3-5-sonnet-20241022-v2:0) and [Cohere Embed Multilingual v3](https://us-west-2.console.aws.amazon.com/bedrock/home?region=us-west-2#/providers?model=cohere.embed-multilingual-v3))
* **_CloudWatch_** (Logs to have a register of all Data asked,generated... to the AI models )
* **_SageMaker_** (JupyterLab, programming-environment. (We willset up a Python 3.12 kernel, the default version is 3.10))

<br>

We will use the following libraries using **_Python_** as the program lenguage to integrate all these services together.
1. **Boto3**
1. **Pandas**
1. **io**
1. **xml.etree.ElementTree**
1. **re**
 
<br>



## PHASE 1

### Summary 
1. With the Patient ID provided ("In the code is a variable but the main ideal is to have a Python Flask Aplication with a UI Interface") we will search his medical report on the **[DAT30_01](https://us-west-2.console.aws.amazon.com/bedrock/home?region=us-west-2#/knowledge-bases:~:text=%2D-,DAT30_01,-Disponible)** with Knowledge Base id '9LU9RAZUQL' provided with the knowledge from bucket **BASE30/[DAT30_01/](https://us-west-2.console.aws.amazon.com/s3/buckets/data-clinic-hackathon-2024?region=us-west-2&bucketType=general&prefix=BASE30/DAT30_01/&showversions=false)**.

1. With the medical report from the patient and the promp template from Phase1 (Phase1-Prompt-Template documented at the end of the document)



## PROMPT TEMPLATES
# PHASE1
***
```python
# COLLECT FILENAMES FROM FOLDER
BUCKET01_PATH = "BASE30/DAT30_01/"

s3_client = boto3.client('s3')
paginator = s3_client.get_paginator('list_objects')
response_iterator = paginator.paginate(Bucket=BUCKET_NAME, Prefix=BUCKET01_PATH)
for res in response_iterator:
    conts = res['Contents']
    keys =  [cont['Key'] for cont in conts]
    break
    
file_names = [key.split("/")[-1] for key in keys]```
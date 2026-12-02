# Lab 15 - Lab 177 - Exercício do AWS Lambda (Desafio)

Documentação do laboratório prático **Exercício do AWS Lambda (Desafio)**, realizado durante o programa **AWS re/Start** em parceria com a **Escola da Nuvem**.

## 1. Objetivo

Desenvolver e configurar uma solução serverless orientada a eventos utilizando AWS Lambda em Python, acionada automaticamente pelo upload de arquivos de texto em um bucket do Amazon S3 para contabilizar o número de palavras e enviar o resultado por e-mail via Amazon SNS.

## 2. Arquitetura e Fluxo da Solução

A automação executa quatro etapas principais:

1. **Upload no Amazon S3:** O envio de um arquivo `.txt` para o bucket `contador-palavras-bruno-02-12-26` dispara um evento de criação de objeto.
2. **Acionamento do AWS Lambda:** O trigger configurado no bucket invoca automaticamente a função `contador-palavras-funcao`, passando os metadados do bucket e do arquivo no objeto `event`.
3. **Processamento em Python:** Utilizando a biblioteca `boto3` e as permissões da role `LambdaAccessRole`, a função lê o conteúdo do arquivo no S3, realiza a contagem de palavras com `split()` e formata a mensagem padrão.
4. **Notificação via Amazon SNS:** A função publica a mensagem no tópico `contador-palavras-topic` com o assunto `Word Count Result`, entregando o resultado por e-mail ao destinatário inscrito.

## 3. Etapas Realizadas

1. **Criação do Tópico SNS:** Criação do tópico Standard `contador-palavras-topic` no Amazon SNS e confirmação da assinatura via protocolo Email.
2. **Criação do Bucket S3:** Criação do bucket `contador-palavras-bruno-02-12-26` na mesma região dos demais recursos para armazenar os arquivos de texto.
3. **Desenvolvimento da Função Lambda:** Criação da função `contador-palavras-funcao` em Python utilizando a role existente `LambdaAccessRole`, implementação da lógica com `boto3` para leitura do objeto S3, contagem de palavras e publicação no SNS no formato `The word count in the <textFileName> file is nnn.`.
4. **Configuração do Trigger e Testes:** Vinculação do bucket `contador-palavras-bruno-02-12-26` como gatilho (trigger) da função Lambda, upload do arquivo `teste.txt` e validação do e-mail recebido com o assunto `Word Count Result` informando 5 palavras.

## 4. Evidências

### Função Lambda integrada ao gatilho do Amazon S3
![Função Lambda e Trigger S3](images/01_lambda_function_s3_trigger.png)

### Arquivo de texto enviado ao bucket Amazon S3
![Bucket S3 com arquivo de teste](images/02_s3_bucket_text_files.png)

### E-mail recebido via Amazon SNS com o resultado da contagem
![Resultado enviado por e-mail via SNS](images/03_sns_email_word_count_result.png)

## 5. Serviços AWS Utilizados

- **AWS Lambda:** Execução serverless do código Python (`contador-palavras-funcao`) em resposta a eventos do S3.
- **Amazon S3:** Armazenamento dos arquivos de texto (`contador-palavras-bruno-02-12-26`) e disparo automático de eventos de upload.
- **Amazon SNS:** Publicação e envio do resultado da contagem por e-mail (`contador-palavras-topic`).
- **AWS IAM:** Concessão de permissões para S3, SNS e CloudWatch Logs por meio da role `LambdaAccessRole`.
- **Amazon CloudWatch Logs:** Registro automático dos logs de execução e diagnóstico da função Lambda.

## 6. Conteúdos Interativos

Acesse a [página do laboratório](https://brunogacarvalho.github.io/lab-177-exercicio-aws-lambda-desafio/) para revisar os principais conceitos por meio de 8 flashcards interativos.

## 7. Créditos

Laboratório realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)

Laboratório realizado como parte da formação em Computação em Nuvem AWS.

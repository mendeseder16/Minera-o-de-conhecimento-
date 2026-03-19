# Minera-o-de-conhecimento-

Amazon Kendra, que é o serviço de busca inteligente da AWS que utiliza IA para indexar documentos e responder perguntas.
Aqui está o fluxo prático para implementar os três passos essenciais:

1. Ingestão de Conhecimento (S3 + Kendra)
Primeiro, subimos os documentos (PDFs de bulas, manuais de farmácia, etc.) para um bucket e conectamos ao Kendra.
python
import boto3

s3 = boto3.client('s3')
kendra = boto3.client('kendra')

# Criando o repositório de conhecimento
def upload_conhecimento(bucket, arquivo):
    s3.upload_file(arquivo, bucket, arquivo)
    print(f"Documento {arquivo} ingerido com sucesso.")

upload_conhecimento('farmacia-conhecimento-123', 'manual_procedimentos.pdf')


2. Criação do Índice e Sincronização
O índice é o "cérebro" que organiza as informações. Após criar o índice no console da AWS, você inicia a sincronização (rastreamento) dos dados.
python
# Simulando a chamada de sincronização do Data Source
def sincronizar_indice(id_indice, id_datasource):
    response = kendra.start_data_source_sync_job(
        Id=id_datasource,
        IndexId=id_indice
    )
    print(f"Sincronização iniciada. ID da Execução: {response['ExecutionId']}")

# Exemplo de uso:
# sincronizar_indice('meu-indice-id', 'meu-datasource-id')


3. Exploração das Funcionalidades (Pesquisa Inteligente)
Agora, em vez de uma busca por palavras-chave comum, você faz perguntas em linguagem natural. 
python
def pesquisar_no_conhecimento(id_indice, pergunta):
    response = kendra.query(
        IndexId=id_indice,
        QueryText=pergunta
    )

    print(f"\nPergunta: {pergunta}")
    for result in response['ResultItems']:
        if result['Type'] == 'ANSWER':
            print(f"Resposta IA: {result['DocumentExcerpt']['Text']}")
            
pesquisar_no_conhecimento('meu-indice-id', "Qual o procedimento para vender remédios controlados?")


O que você ganha com isso:
Ingestão: Transforma dados não estruturados (PDF, Word, TXT) em dados pesquisáveis.
Índice: Otimiza a velocidade de resposta e entende o contexto técnico da sua farmácia.
Exploração: Permite que atendentes ou clientes encontrem respostas complexas sem ler manuais inteiros

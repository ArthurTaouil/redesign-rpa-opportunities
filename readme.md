## Projetos no Repositório

- **Redesign_Dispacher_Opportunities/:** lê a aba Opportunities (a partir do B9) do arquivo Excel, gera o ID sequencial (rowIndex + 1) e enfileira os registros em Opportunities_Queue (pasta configurada no Orchestrator).
    
- **Redesign_Performer_Forms/:** consome Opportunities_Queue em um Do While envolto de um Try Catch, filtra as oportunidades com Country igual a USA ou Germany, preenche e envia o Forms no navegador, atualiza o status da transação e dispara e-mail final de confirmação quando não há mais itens na fila do Orchestrator.
    

## Regras de negócio aplicadas

- **Elegibilidade:** apenas registros com Country em USA ou Germany disparam o preenchimento do formulário.
    
- **Moeda:** GERMANY → EUR; USA → USD.
    
- **Classificação de valor:** CDbl(TotalPrice) > 10000.
    
- **Estágio (Stage):** ramificação para Closed Won, Closed Lost ou demais estágios.
    
- **Encerramento:** envio de notificação por e-mail via SendEmailConnections após o esvaziamento da fila.
    

## Correções de erros do projeto

Durante a apresentação ao vivo, o fluxo enviou e-mail, mas os itens ficaram travados na fila do Orchestrator e não possuíam referência. Abaixo está o diagnóstico e como eu consertei:

1. **Get Transaction Item sem vínculo de saída**
    
    - **Problema:** o item era marcado como In Progress no Orchestrator, mas não era atribuído à variável TransactionItem, fazendo TransactionItem IsNot Nothing avaliar como False e encerrando o loop antes da hora.
        
    - **Correção:** liguei a saída Transaction item do Get Transaction Item na variável TransactionItem.
        
2. **Faltava marcar sucesso**
    
    - **Problema:** só os países ignorados recebiam Set Transaction Status (Successful), então os itens enviados pro Forms ficavam presos em In Progress.
        
    - **Correção:** inclusão da atualização de status (Successful) também no encerramento do fluxo.
        
3. **Coluna Reference vazia na fila Opportunities_Queue**
    
    - **Problema:** dificultava achar qual linha da planilha era cada item na fila, pois era preciso clicar individualmente em cada entrada.
        
    - **Correção:** preenchi o campo Reference no Add Queue Item do Dispatcher com "OPP-" + (rowIndex + 1).ToString, ficando, assim, OPP-x (OPP significando Opportunities).
        
4. **E-mail final com rascunho e aspas**
    
    - **Problema:** o e-mail não foi enviado, só ficava como rascunho, e percebi que o texto continha aspas.
        
    - **Correção:** SaveAsDraft = False e limpeza das aspas.
        

## Pré-requisitos e execução

- **Orchestrator:** crie a fila Opportunities_Queue na sua pasta do Orchestrator e ajuste o FolderPath nos dois projetos caso use uma pasta diferente.
    
- **Planilha de entrada:** o arquivo Opportunities 2026-12-23.xlsx está incluído neste repositório; antes de rodar o Dispatcher, aponte o caminho dele na atividade Read Range Workbook.
    
- **Navegador:** é necessário usar o Microsoft Edge com a extensão do UiPath habilitada, pois os seletores do Use Application/Browser foram mapeados especificamente para o msedge.exe com o Google Forms aberto.
    
- **Gmail:** reconfigure a conexão na atividade Send Email usando a sua conta autenticada no UiPath Studio.
    
- **Ordem de execução:** execute primeiro o Redesign_Dispacher_Opportunities para carregar os itens na fila e, em seguida, o Redesign_Performer_Forms até o log encerrar com No Transaction Data.
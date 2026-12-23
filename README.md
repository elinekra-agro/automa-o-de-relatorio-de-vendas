# Automação de Análise e Envio de Relatório de Vendas

Projeto em Python desenvolvido para automatizar todo o fluxo diário de extração, análise e envio do relatório de vendas do dia anterior por e-mail. A solução elimina tarefas manuais repetitivas, reduz o risco de erros operacionais e garante agilidade na entrega dos indicadores de desempenho.

## Objetivo
Automatizar de ponta a ponta a rotina matinal de acompanhamento de vendas: desde o acesso ao sistema interno da empresa e download da base de dados até o cálculo dos indicadores principais e o envio do relatório formatado para os destinatários.

## Fluxo da Automação
O script executa automaticamente as seguintes etapas:

1. **Acesso ao sistema:** Abre o navegador Google Chrome e navega até o sistema da empresa.
2. **Extração de dados:** Realiza o download da tabela com os registros de vendas do dia anterior.
3. **Análise de dados:** Lê a base baixada e calcula automaticamente os principais indicadores:
   * **Faturamento total** (somatório das vendas);
   * **Quantidade total de produtos vendidos**.
4. **Envio do relatório por e-mail:**
   * Acessa o serviço de e-mail pelo navegador;
   * Preenche o destinatário e o assunto do relatório;
   * Redige e cola no corpo da mensagem o texto formatado com os resultados da análise;
   * Finaliza o envio automaticamente.

## Tecnologias Utilizadas
* **Python** (Jupyter Notebook — `meu primeiro projeto.ipynb`)
* **PyAutoGUI** — Automação de interface gráfica (controle de mouse, teclado e atalhos)
* **Pyperclip** — Manipulação da área de transferência para colar textos preservando acentuação e formatação
* **Pandas** — Leitura da tabela baixada e processamento/análise dos dados *(ajuste caso tenha usado outra biblioteca)*
* **Time** — Controle de pausas estratégicas para carregamento de páginas e downloads

## Como Executar
1. **Instale as dependências:**
   ```bash
   pip install pyautogui pyperclip pandas openpyxl

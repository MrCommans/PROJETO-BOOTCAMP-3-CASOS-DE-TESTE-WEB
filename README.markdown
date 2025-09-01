# Teste de Funcionalidade de Compartilhamento de Carros - Sprint 3 TripleTen

## Visão Geral

Este projeto foi desenvolvido como parte do **Sprint 3 do Bootcamp de Análise de QA da TripleTen**. O objetivo foi testar a funcionalidade de **compartilhamento de carros** do aplicativo **Urban Routes**, com foco no formulário de reserva, janelas de pagamento e função de locação de carros. O projeto envolveu a criação de checklists e casos de teste, execução de testes em dois ambientes (Google Chrome e Firefox) e documentação de bugs no Jira.

## Objetivos do Projeto

- **Criar checklists de teste**: Desenvolver checklists para o layout do formulário de reserva e para a funcionalidade das janelas "Método de pagamento" e "Adicionar cartão", utilizando particionamento de classes de equivalência e análise de valores-limite.
- **Escrever casos de teste**: Preparar casos de teste para o botão "Reservar" e a função de locação de carro, cobrindo cenários positivos e negativos.
- **Executar testes**: Validar o layout em dois ambientes (Google Chrome 800x600 e Firefox 1920x1080) e a lógica do aplicativo em um ambiente, marcando os resultados como APROVADO ou REPROVADO.
- **Relatar bugs**: Documentar bugs encontrados no Jira e vincular os IDs dos relatórios às planilhas de teste.

## Metodologia

1. **Checklist para o Layout do Formulário de Reserva**:
   - Escolhi a opção de corrida "Luxury" e analisei o layout do formulário de reserva, incluindo ortografia, disposição dos elementos e aparência (mapa de navegação e pop-ups como "Carro reservado", "Você tem certeza que quer cancelar sua viagem?" e "Viagem cancelada").
   - Registrei o checklist na aba "1. Checklist do layout" do modelo do Google Sheets.

2. **Checklist para "Método de pagamento" e "Adicionar cartão"**:
   - Consultei os requisitos correspondentes e usei particionamento de classes de equivalência e análise de valores-limite para criar um checklist, incluindo testes positivos (ex.: entrada válida de cartão) e negativos (ex.: cartão inválido).
   - Documentei na aba "2. Checklist para 'Método de pagamento' e 'Adicionar cartão'" do modelo.

3. **Casos de Teste para o Botão "Reservar"**:
   - Baseado na seção "Botão Reservar" dos requisitos, escrevi casos de teste para cenários positivos (ex.: reserva com dados válidos) e negativos (ex.: reserva sem preenchimento obrigatório).
   - Registrei na aba "3. Casos de teste para o botão 'Reservar'" do modelo.

4. **Casos de Teste para a Função de Locação de Carro**:
   - Com base na seção "Reservar carro" dos requisitos, criei casos de teste para cenários positivos e negativos, cobrindo o processo de locação.
   - Documentei na aba "4. Casos de teste para locação" do modelo.

5. **Execução de Testes e Relatórios de Bugs**:
   - Testei o layout em dois ambientes:
     - Google Chrome (resolução 800x600)
     - Firefox (resolução 1920x1080)
   - Testei a lógica do aplicativo em um dos ambientes.
   - Marquei os resultados como APROVADO ou REPROVADO nas planilhas.
   - Para testes reprovados, criei relatórios de bug no Jira, incluindo título, etapas, resultados esperado e real, e prioridade (Bloqueador, Crítico, Grande, Pequeno ou Trivial).
   - Vinculei os IDs dos relatórios de bug às colunas correspondentes nas planilhas.

## Ferramentas Utilizadas

- **Google Chrome e Firefox**: Navegadores para execução dos testes em resoluções 800x600 e 1920x1080, respectivamente.
- **Google Sheets**: Para documentar checklists e casos de teste.
- **Google Docs**: Para anexar o link do modelo do Google Sheets e outros links necessários.
- **Jira**: Para registro de relatórios de bugs.
- **Figma**: Para análise dos designs do compartilhamento de carro na aba "Rotas de carsharing".
- **Urban Routes**: Aplicativo testado, acessado via servidor remoto.

## Estrutura do Repositório

- `Teste de Compartilhamento de Carros - Urban Routes.xlsx`: Modelo preenchido com checklists, casos de teste e links para relatórios de bugs (nomeado como "[Seu Nome], [Sobrenome], [Grupo] — 3º sprint").
- `Teste de Compartilhamento de Carros - Urban Routes.docx`: Documento com links para o modelo do Google Sheets e outros recursos (nomeado conforme instruções).
- `README.md`: Este arquivo, descrevendo o projeto.

## Resultados

- Criei checklists detalhados para o layout do formulário de reserva e para a funcionalidade das janelas "Método de pagamento" e "Adicionar cartão", utilizando técnicas de particionamento de classes de equivalência e valores-limite.
- Desenvolvi casos de teste completos para o botão "Reservar" e a função de locação de carro, cobrindo cenários positivos e negativos.
- Executei testes nos ambientes especificados, identificando e relatando bugs no Jira com documentação clara e precisa.
- Contribuí para a garantia de qualidade do recurso de compartilhamento de carros do Urban Routes, assegurando que os problemas fossem devidamente registrados para correção.

## Sobre Mim

Sou um profissional em transição de carreira para a área de Qualidade de Software, com formação no **Bootcamp de Análise de QA da TripleTen**. Minha experiência prévia em ambientes dinâmicos me proporcionou habilidades como atenção aos detalhes, organização e colaboração. Estou comprometido em aplicar meus conhecimentos em QA para garantir a qualidade de produtos digitais e continuar evoluindo na área de tecnologia.

## Contato

- 📍 São Paulo, Brasil
- 📧 luis_commans@hotmail.com
- 🔗 https://www.linkedin.com/in/danilocommansqa
- 💻 https://github.com/MrCommans

Obrigado por visitar meu repositório! 🚖

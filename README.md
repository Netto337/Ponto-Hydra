# Hydra Ponto Digital V2 — integração 0026

Desenvolvido por NexaLink Tecnologia. Base: código Ponto-Hydra recebido (commit e3563af2a94e5ec7608bcdfe72d889e30ebef2ba) e protótipo visual V2 aprovado.

## Publicação

1. Guarde o ZIP original do repositório e confirme um backup restaurável do Supabase. As migrações 0005–0025 e testes correspondentes devem estar aplicados.
2. Extraia este ZIP. Envie os arquivos `index.html`, `style.css`, `app.js`, `icons.js`, `afd.js`, `config.js` para a raiz de uma branch de teste do repositório. O README pode ser atualizado junto; o workflow original em `.github/workflows/static.yml` foi preservado. Não substitua a pasta `.github` se já estiver correta.
3. Teste em ambiente HTTPS com uma conta administrativa e depois uma conta de síndico. Não compartilhe senhas nem chaves secretas. `config.js` mantém a URL e a chave publicável originais; autorização é controlada pelo banco.
4. Somente após os testes, publique na branch `main`. O workflow existente publica no GitHub Pages. Verifique Actions e recarregue com Ctrl+F5.

## Validação 0027 sugerida

- Login administrador; conferir os 4 funcionários e 45 marcações na base observada antes da integração (os números podem mudar com novas importações).
- Frequência: escolher período com registros reais, verificar as batidas com o AFD original. A V2 retorna apuração preliminar; jornadas não configuradas aparecem como pendência.
- Jornadas: configurar horários e vigência reais de um funcionário, validar a carga prevista e histórico. Não apagar a jornada antiga.
- Benefícios: escolher funcionário, informar VT/VA reais e data de vigência, verificar histórico e cálculo. A mesma vigência não pode ser regravada pela RPC atual; correção dessa mesma data exige evolução controlada do banco. Sábados/domingos/feriados são regras individuais, não gatilhos por duração do turno.
- AFD: analisar arquivo original, confirmar somente se apropriado; validar detecção de duplicidade. Parser original preservado, sem validação de assinatura/CRC.
- Calendário, justificativas e banco de horas: testar com dados autorizados ou em base isolada. Não criar lançamentos fictícios na produção.
- Fechamento: conferir totais e pendências; apenas rascunho/em revisão, sem bloqueio definitivo.
- Síndico: convidar conta separada no Supabase Auth, confirmar e-mail, usar UUID em Gestão de usuários; testar login em janela anônima, único menu Horários e pontos, ausência de informações financeiras e administrativas. Testar revogação e novo acesso.
- Relatórios: CSV compatível com Excel e impressão/salvar PDF pelo navegador.

## Limitações

A integração utiliza as RPCs instaladas conforme as migrações compartilhadas no chat. A aplicação não executa migrações, não cria usuários Auth diretamente e não altera dados sem ação do usuário. O fechamento definitivo, apuração noturna automática, tolerâncias legais, edição em massa de benefícios e correção de benefícios na mesma vigência ainda não foram implementados. Cadastros de funcionários continuam sendo sincronizados pelo AFD. Os cálculos de benefícios são previsões; não efetuam pagamentos. O saldo do banco de horas precisa de conferência. O SDK Supabase é carregado por CDN conforme o código original.

## Verificações locais

Sintaxe JavaScript validada via Node. Navegação dos 13 módulos administrativos, payload de gravação de benefícios, login simulado de síndico com apenas um menu e ausência de consultas diretas a tabelas no perfil viewer verificados em Chromium com cliente Supabase simulado, sem exceções JS observadas. Não foram feitos testes de ponta a ponta no Supabase real, nem publicação ou backup do servidor.

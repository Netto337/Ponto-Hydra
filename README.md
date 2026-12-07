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

## V2.1 — categorias de jornadas (0026.01)

**Ordem:** confirme um backup restaurável, execute o SQL `0026_01_v21_categorias_jornadas.sql` no Supabase (entregue separadamente), depois execute `0026_02_v21_testes_categorias.sql` por inteiro. Só publique os arquivos da aplicação após validar os resultados. Não envie os SQLs para o GitHub Pages. O resultado inicial esperado é 9 modelos, 2 prontos, 0 vinculações; funcionários e marcações preservados (4 e 45 na última conferência, se não houve novas importações).

- Menu Categorias: os dois modelos ASG 12×36 já possuem horários e intervalos definidos. Porteiros diurno/noturno e ronda noturno têm turnos definidos, mas estão pendentes até a confirmação dos intervalos. Encarregada, líder e ronda diurno têm escala e horários em aberto. Manutenção possui escala 5×2 e horários em aberto.
- Para criar ou editar, use o formulário de modelo. Salve como pendente se faltarem horários. Marque horários conferidos para habilitar a aplicação; campos de intervalo vazios significam ausência de intervalo, não intervalo desconhecido.
- Para aplicar, escolha a categoria, a data de vigência/primeiro plantão A, selecione os funcionários e escolha A/B nas escalas 12×36. O primeiro plantão B ocorre no dia seguinte, quando começa sua nova vigência; a jornada anterior permanece até lá. Não presuma a turma: confira o calendário real. Para 5×2, selecione os cinco dias trabalhados. Alterações futuras já cadastradas ou a mesma vigência bloqueiam o lote inteiro. 
- Editar o modelo não muda as jornadas existentes. Para alterar todos os funcionários vinculados, salve o modelo, use “Selecionar vinculados à categoria”, confirme a turma e a nova vigência e aplique. O histórico de versões e a trilha de auditoria são preservados. O vínculo vigente exibido corresponde à versão de jornada vigente; uma versão individual posterior aparece como Individual. Não há exclusão de categorias vinculadas: desative para impedir futuras aplicações.
- Benefícios individuais e a área restrita do síndico permanecem inalterados. A consulta do síndico recebe as novas jornadas pelas funções existentes; a apuração noturna continua exigindo revisão. Nenhum empregado foi atribuído automaticamente a uma categoria.
- Verificações locais V2.1: sintaxe JS validada por Node; teste em Chromium com Supabase simulado confirmou editor ASG, horários abertos de manutenção, seleção coletiva e payload A/B, listagem de funcionários e menu restrito do síndico. Não foi possível executar a migração SQL no Supabase real; a consulta de teste foi fornecida para validação. Nenhuma publicação foi realizada.

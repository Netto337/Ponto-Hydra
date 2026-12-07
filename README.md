# Hydra Ponto Digital V2.2 — usabilidade e almoço da portaria

## Atualização incremental (07/12/2026)

1. Confirme backup restaurável do Supabase e preserve a versão atual do GitHub.
2. Execute `0026_03_v22_almocos_portaria` fornecido no chat, antes de publicar. A migração usa as tabelas e RPCs V2.1 existentes; não atribui horários a funcionários. O modelo genérico original só é reaproveitado se estiver intacto e sem vinculações. As novas variações são rascunhos com retorno sugerido uma hora depois (11–12, 12–13, 13–14), a confirmar pelo administrador. O noturno não foi alterado.
3. Envie os arquivos atualizados do ZIP para a raiz de uma branch de teste. Para a V2.1 já publicada, bastam `index.html`, `app.js` e `style.css`; a versão do cache foi alterada para 2.2. O pacote completo conserva `afd.js`, `icons.js`, `config.js` e workflow original. Não é necessário alterar o workflow.
4. Na interface, abra Categorias → Vincular funcionários (ou Modelos e horários). Escolha o modelo, confira a data do primeiro plantão A e B, confirme o intervalo nos modelos pendentes, marque os funcionários e atribua turmas em lote. A aplicação salva novas vigências. Modelos com conflito de vigência não podem ser aplicados. Alterar o modelo não reaplica jornadas automaticamente.
5. Confira também os atalhos do painel, filtros da equipe e benefícios, histórico e login do síndico. Só publique em main após validação.

## Testes da V2.2

Sintaxe Node e testes Chromium com Supabase simulado: grupos de almoço de portaria, bloqueio de modelos pendentes, edição e confirmação, filtros por nome/estado, seleção e atribuição A/B, datas alternadas, payload RPC, atalho por funcionário, cópia de horários semanais, histórico, atalhos do painel, busca de benefícios e menu exclusivo do síndico. Não houve execução no Supabase real nem teste com usuários reais. Não foram alterados motores de cálculo, permissões, importador AFD ou valores de benefício. A migração 0026.03 ainda precisa ser executada no banco real.

---

# Hydra Ponto Digital V2 — integração 0026

Desenvolvido por NexaLink Tecnologia. Base: código Ponto-Hydra recebido (commit e3563af2a94e5ec7608bcdfe72d889e30ebef2ba) e protótipo visual V2 aprovado.

## Publicação

1. Guarde o ZIP original do repositório e confirme um backup restaurável do Supabase. As migrações 0005–0025 e testes correspondentes devem estar aplicados.
2. Extraia este ZIP. Envie os arquivos `index.html`, `style.css`, `app.js`, `icons.js`, `afd.js`, `config.js` para a raiz de uma branch de teste do repositório. O README pode ser atualizado junto; o workflow original em `.github/workflows/static.yml` foi preservado. Não substitua a pasta `.github` se já estiver correta.
3. Teste em ambiente HTTPS com uma conta administrativa e depois uma conta de síndico. Não compartilhe senhas nem chaves secretas. `config.js` mantém a URL e a chave publicável originais; autorização é controlada pelo banco.
4. Somente após os testes, publique na branch `main`. O workflow existente publica no GitHub Pages. Verifique Actions e recarregue com Ctrl+F5.

## Validação 0027 sugerida

- Login administrador; conferir os 37 funcionários (35 ativos) e 393 marcações observados no teste 0027.01 (os números podem mudar com novas importações).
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

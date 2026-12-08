# baudelario21.github.io
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Nexo Fintech — plataforma de gestão financeira, crédito e investimentos.">
  <title>Nexo Fintech | Plataforma financeira</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: { extend: { colors: {
        nexo: { navy: '#14243d', navy2: '#1d3452', green: '#24a47d', lime: '#d7f36a', pale: '#f2f6fa', ink: '#1b2b43', muted: '#8794a7' }
      }, boxShadow: { soft: '0 8px 28px rgba(20,36,61,.06)' } } }
    }
  </script>
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <div class="app-shell">
    <aside class="sidebar" id="sidebar" aria-label="Menu principal">
      <div class="brand">
        <div class="brand-mark">n.</div>
        <div><strong>nexo</strong><span>FINTECH PLATFORM</span></div>
      </div>
      <p class="nav-caption">WORKSPACE</p>
      <nav class="nav-list">
        <button class="nav-link active" data-view="overview"><span class="nav-icon">▦</span>Visão geral</button>
        <button class="nav-link" data-view="clients"><span class="nav-icon">♙</span>Cadastro de cliente</button>
        <button class="nav-link" data-view="credit"><span class="nav-icon">↗</span>Simular crédito</button>
        <button class="nav-link" data-view="transactions"><span class="nav-icon">⇄</span>Movimentações</button>
        <button class="nav-link" data-view="investment"><span class="nav-icon">◉</span>Resgate de investimento</button>
      </nav>
      <div class="sidebar-bottom">
        <div class="help-card">
          <strong>Precisa de ajuda?</strong>
          <p>Acesse a central de suporte da plataforma Nexo.</p>
          <a href="mailto:suporte@nexofintech.com">Acessar suporte ↗</a>
        </div>
        <div class="profile-row"><div class="avatar">MC</div><div><strong>Mariana Costa</strong><small>Administradora</small></div><span class="profile-more">•••</span></div>
      </div>
    </aside>

    <main class="main-area">
      <header class="topbar">
        <button class="mobile-menu" id="mobileMenu" aria-label="Abrir menu" aria-expanded="false">☰</button>
        <div class="environment"><span class="status-dot"></span> Ambiente de operação <span class="crumb-divider">/</span> <span id="breadcrumb">Painel / Visão geral</span></div>
        <div class="top-actions"><label class="search-global"><span>⌕</span><input type="search" placeholder="Buscar cliente, transação..."></label><button class="icon-button" aria-label="Notificações">♧<i></i></button></div>
      </header>

      <div class="content-wrap">
        <!-- VISÃO GERAL -->
        <section class="view active" id="view-overview">
          <div class="page-heading heading-with-actions">
            <div><p class="eyebrow">TERÇA-FEIRA, 13 DE OUTUBRO DE 2026</p><h1>Bom dia, Mariana ☀</h1><p class="subtitle">Acompanhe a saúde financeira e as principais operações da sua carteira.</p></div>
            <div class="heading-actions"><button class="btn btn-light" id="exportReport">⇩ Exportar relatório</button><button class="btn btn-primary" data-go="transactions">＋ Novo lançamento</button></div>
          </div>
          <div class="stats-grid">
            <article class="stat-card"><div class="stat-top"><span>Saldo sob gestão</span><span class="stat-symbol green-bg">✥</span></div><strong>R$ 284.650,90</strong><small class="positive">↗ 8,4% <em>vs. mês anterior</em></small></article>
            <article class="stat-card"><div class="stat-top"><span>Clientes ativos</span><span class="stat-symbol blue-bg">♙</span></div><strong>1.248</strong><small class="positive">↗ 6,0% <em>novos neste mês</em></small></article>
            <article class="stat-card"><div class="stat-top"><span>Crédito concedido</span><span class="stat-symbol yellow-bg">↗</span></div><strong>R$ 96.300,00</strong><small class="positive">↗ 4,2% <em>nos últimos 30 dias</em></small></article>
            <article class="stat-card"><div class="stat-top"><span>Operações pendentes</span><span class="stat-symbol gray-bg">◷</span></div><strong>12</strong><small class="negative">3 prioritárias <em>requerem análise</em></small></article>
          </div>
          <div class="overview-grid">
            <article class="panel chart-panel">
              <div class="panel-heading"><div><h2>Fluxo financeiro</h2><p>Entradas e saídas consolidadas</p></div><select aria-label="Período do fluxo"><option>Últimos 6 meses</option><option>Últimos 30 dias</option><option>Últimos 12 meses</option></select></div>
              <div class="chart-legend"><span><i class="legend-in"></i>Entradas</span><span><i class="legend-out"></i>Saídas</span></div>
              <div class="bar-chart" aria-label="Gráfico ilustrativo de entradas e saídas"><div class="y-labels"><span>R$ 60k</span><span>R$ 40k</span><span>R$ 20k</span><span>R$ 0</span></div><div class="bars-area"><div class="bar-group"><i style="height:58%"></i><b style="height:34%"></b><small>Mai</small></div><div class="bar-group"><i style="height:44%"></i><b style="height:27%"></b><small>Jun</small></div><div class="bar-group"><i style="height:68%"></i><b style="height:43%"></b><small>Jul</small></div><div class="bar-group"><i style="height:54%"></i><b style="height:32%"></b><small>Ago</small></div><div class="bar-group"><i style="height:78%"></i><b style="height:49%"></b><small>Set</small></div><div class="bar-group"><i style="height:64%"></i><b style="height:39%"></b><small>Out</small></div></div></div>
            </article>
            <div class="side-panels">
              <article class="panel health-panel"><div class="panel-heading"><div><h2>Saúde da carteira</h2><p>Indicador de acompanhamento</p></div><span class="pill pill-green">Estável</span></div><div class="health-content"><div class="health-ring"><span>86</span></div><div><strong>Bom desempenho</strong><p>Os indicadores estão dentro da faixa esperada para este período.</p></div></div><div class="pill-row"><span class="pill pill-green">● Liquidez saudável</span><span class="pill pill-blue">● Risco moderado</span></div></article>
              <article class="panel quick-panel"><div class="panel-heading"><div><h2>Ações rápidas</h2><p>Acesse operações frequentes</p></div></div><div class="quick-actions"><button data-go="clients"><span>♙</span>Cadastrar cliente</button><button data-go="credit"><span>↗</span>Simular crédito</button><button data-go="investment"><span>◉</span>Resgatar</button></div></article>
            </div>
          </div>
          <article class="panel activity-panel"><div class="panel-heading"><div><h2>Atividade recente</h2><p>Últimas movimentações registradas na plataforma</p></div><button class="text-link" data-go="transactions">Ver todas as movimentações »</button></div><div class="table-scroll"><table><thead><tr><th>CLIENTE</th><th>OPERAÇÃO</th><th>DATA</th><th>VALOR</th><th>STATUS</th></tr></thead><tbody><tr><td><span class="person"><i class="person-avatar mint">AF</i><span><b>Ana Ferreira</b><small>Cliente • 64281</small></span></span></td><td>Aplicação CDB</td><td>13 out, 10:42</td><td class="money-in">+ R$ 2.500,00</td><td><span class="pill pill-green">Concluída</span></td></tr><tr><td><span class="person"><i class="person-avatar lavender">RL</i><span><b>Rafael Lima</b><small>Cliente • 64718</small></span></span></td><td>Parcela de crédito</td><td>13 out, 09:18</td><td class="money-in">+ R$ 487,90</td><td><span class="pill pill-green">Concluída</span></td></tr><tr><td><span class="person"><i class="person-avatar sand">CM</i><span><b>Carla Mendes</b><small>Cliente • 64468</small></span></span></td><td>Solicitação de resgate</td><td>12 out, 16:05</td><td class="money-out">R$ 1.200,00</td><td><span class="pill pill-yellow">Em análise</span></td></tr></tbody></table></div></article>
        </section>

        <!-- CADASTRO -->
        <section class="view" id="view-clients">
          <div class="page-heading heading-with-actions"><div><p class="eyebrow">RELACIONAMENTO · CLIENTES</p><h1>Cadastro de cliente</h1><p class="subtitle">Registre um novo cliente e organize as informações para análise da conta.</p></div><button class="btn btn-light" id="saveDraft">▣ Salvar rascunho</button></div>
          <div class="form-layout">
            <form class="panel form-panel" id="clientForm">
              <div class="form-section"><div class="section-title"><span>01</span><div><h2>Dados pessoais</h2><p>Informações para identificação do titular.</p></div></div><div class="field-grid"><label class="field full">Nome completo *<input name="name" required placeholder="Ex.: Camila Rodrigues Santos"></label><label class="field">CPF *<input name="cpf" required inputmode="numeric" maxlength="14" placeholder="000.000.000-00"></label><label class="field">Data de nascimento *<input name="birth" type="date" required></label><label class="field">E-mail *<input name="email" type="email" required placeholder="nome@email.com"></label><label class="field">Celular *<input name="phone" required inputmode="tel" placeholder="(11) 99999-9999"></label></div></div>
              <div class="form-section"><div class="section-title"><span>02</span><div><h2>Endereço e perfil</h2><p>Dados complementares para manter o cadastro completo.</p></div></div><div class="field-grid"><label class="field">CEP *<input name="cep" required placeholder="00000-000"></label><label class="field">Cidade *<input name="city" required placeholder="Ex.: São Paulo"></label><label class="field">Renda mensal estimada<select name="income"><option value="">Selecione uma faixa</option><option>Até R$ 2.000</option><option>R$ 2.001 a R$ 5.000</option><option>R$ 5.001 a R$ 10.000</option><option>Acima de R$ 10.000</option></select></label><label class="field">Perfil de relacionamento<select name="profile"><option>Conta digital</option><option>Investimentos</option><option>Crédito</option><option>Conta e investimentos</option></select></label></div></div>
              <div class="form-footer"><label class="check-label"><input type="checkbox" required> Dados protegidos conforme política de privacidade.</label><div><button class="btn btn-light" type="reset">Limpar</button><button class="btn btn-primary" type="submit">✓ Cadastrar cliente</button></div></div>
            </form>
            <aside class="form-aside"><article class="panel checklist-panel"><div class="panel-heading"><div><h2>Checklist de cadastro</h2><p>Etapas para concluir o registro</p></div><span class="pill pill-blue">Etapa 1 de 3</span></div><ol class="checklist"><li class="done"><i>✓</i><span><b>Identificação básica</b><small>Nome, CPF e data de nascimento</small></span></li><li><i>2</i><span><b>Validação de contato</b><small>Confirmar e-mail e telefone cadastrado</small></span></li><li><i>3</i><span><b>Análise do perfil</b><small>Revisar os dados antes de ativar a conta</small></span></li></ol><div class="info-note">ⓘ Por que solicitar esses dados?<br><small>O cadastro completo ajuda a manter os registros organizados e identificar pendências antes da ativação.</small></div></article><article class="panel summary-panel"><h2>Resumo de cadastros</h2><div class="summary-stats"><div><small>Este mês</small><strong>+36</strong></div><div><small>Aguardando validação</small><strong>08</strong></div></div><p class="sync-note">● Última sincronização há 4 min</p></article></aside>
          </div>
        </section>

        <!-- CRÉDITO -->
        <section class="view" id="view-credit">
          <div class="page-heading heading-with-actions"><div><p class="eyebrow">CRÉDITO · SIMULAÇÃO</p><h1>Monte uma proposta de crédito</h1><p class="subtitle">Ajuste o valor e o prazo para visualizar uma estimativa das parcelas antes de registrar a proposta.</p></div><span class="pill pill-green live-pill">● Simulação em tempo real</span></div>
          <div class="credit-layout">
            <article class="panel credit-controls"><div class="panel-heading"><div><h2>Parâmetros da proposta</h2><p>Personalize as condições do crédito.</p></div><span class="pill pill-blue">Pré-análise</span></div>
              <div class="range-block"><div class="range-label"><span>Valor solicitado</span><strong id="loanAmountLabel">R$ 8.000,00</strong></div><input id="loanAmount" type="range" min="1000" max="25000" step="500" value="8000"><div class="range-limits"><span>R$ 1.000</span><span>R$ 25.000</span></div></div>
              <div class="range-block"><div class="range-label"><span>Prazo de pagamento</span><small>Em parcelas mensais</small></div><div class="term-options"><button data-months="6">6 meses</button><button class="selected" data-months="12">12 meses</button><button data-months="18">18 meses</button><button data-months="24">24 meses</button></div></div>
              <div class="range-block"><div class="range-label"><span>Taxa de juros mensal</span><strong id="rateLabel">2,19% a.m.</strong></div><input id="loanRate" type="range" min="1.2" max="3.5" step="0.01" value="2.19"><div class="range-limits"><span>1,20% a.m.</span><span>3,50% a.m.</span></div></div>
              <div class="field client-select"><label class="field">Cliente da proposta<select id="creditClient"><option value="">Selecionar cliente...</option><option>Ana Ferreira</option><option>Rafael Lima</option><option>Carla Mendes</option></select></label><button class="btn btn-light" data-go="clients">＋ Novo</button></div>
              <div class="credit-foot"><small>ⓘ Valores estimados, sujeitos à análise de crédito.</small><button class="btn btn-light" id="resetCredit">↻ Restaurar padrão</button></div>
            </article>
            <div class="credit-results"><article class="result-card"><small>Valor estimado da parcela</small><strong id="installmentValue">R$ 765,33</strong><small>por mês · sistema de parcelas fixas</small><div class="result-lines"><div><span>Valor solicitado</span><b id="resultPrincipal">R$ 8.000,00</b></div><div><span>Juros estimados no período</span><b id="resultInterest">R$ 1.183,96</b></div><div><span>Total estimado a pagar</span><b id="resultTotal">R$ 9.183,96</b></div></div><div class="result-bottom"><span>● Simulação não vinculativa</span><button class="btn btn-lime" id="registerProposal">Registrar proposta →</button></div></article><article class="panel payment-panel"><div class="panel-heading"><div><h2>Visão do pagamento</h2><p>Distribuição estimada do valor total</p></div><small id="installmentCount">12 parcelas</small></div><div class="payment-progress"><i id="principalBar"></i><b id="interestBar"></b></div><div class="payment-breakdown"><div><small>Principal</small><strong id="breakPrincipal">R$ 8.000</strong></div><div><small>Juros</small><strong id="breakInterest">R$ 1.183,96</strong></div><div><small>Custo total</small><strong id="breakCost">14,8%</strong></div></div></article><p class="next-step">＋ <b>Próximo passo</b><br>Registre a proposta para encaminhar os dados à etapa de análise.</p></div>
          </div>
        </section>

        <!-- MOVIMENTAÇÕES -->
        <section class="view" id="view-transactions">
          <div class="page-heading heading-with-actions"><div><p class="eyebrow">OPERAÇÕES · LIVRO DE LANÇAMENTOS</p><h1>Movimentações</h1><p class="subtitle">Consulte, filtre e registre entradas e saídas da conta em um único lugar.</p></div><div class="heading-actions"><button class="btn btn-light" id="exportCsv">⇩ Exportar CSV</button><button class="btn btn-primary" id="newTransaction">＋ Novo lançamento</button></div></div>
          <div class="transaction-stats"><article class="panel mini-stat"><span class="stat-symbol green-bg">↙</span><div><small>Entradas no período</small><strong>R$ 42.850,00</strong></div></article><article class="panel mini-stat"><span class="stat-symbol yellow-bg">↗</span><div><small>Saídas no período</small><strong>R$ 18.420,50</strong></div></article><article class="panel mini-stat"><span class="stat-symbol blue-bg">＝</span><div><small>Saldo líquido</small><strong>R$ 24.429,50</strong></div></article></div>
          <div class="filter-bar"><label class="filter-search">⌕ <input type="search" id="transactionSearch" placeholder="Buscar por cliente ou descrição..."></label><select id="typeFilter" aria-label="Filtrar por tipo"><option value="all">Todos os tipos</option><option value="Entrada">Entradas</option><option value="Saída">Saídas</option></select><select id="statusFilter" aria-label="Filtrar por status"><option value="all">Todos os status</option><option>Concluída</option><option>Em análise</option><option>Agendada</option></select><span class="records-count" id="recordsCount">6 registros</span></div>
          <article class="panel ledger-panel"><div class="panel-heading"><div><h2>Livro de lançamentos</h2><p>Registros mais recentes · Atualizado agora</p></div><button class="icon-button subtle" aria-label="Configurações da tabela">⚙</button></div><div class="table-scroll"><table class="ledger-table"><thead><tr><th><input type="checkbox" id="selectAll" aria-label="Selecionar todos"></th><th>DESCRIÇÃO</th><th>CATEGORIA</th><th>DATA E HORA</th><th>TIPO</th><th>VALOR</th><th>STATUS</th><th></th></tr></thead><tbody id="transactionRows">
            <tr data-type="Entrada" data-status="Concluída"><td><input type="checkbox"></td><td><span class="ledger-desc"><i class="ledger-icon mint">↙</i><span><b>Aplicação CDB</b><small>Ana Ferreira • 64281</small></span></span></td><td>Investimentos</td><td>13 out 2026, 10:42</td><td><span class="pill pill-green">Entrada</span></td><td class="money-in">R$ 2.500,00</td><td><span class="pill pill-green">● Concluída</span></td><td>···</td></tr>
            <tr data-type="Entrada" data-status="Concluída"><td><input type="checkbox"></td><td><span class="ledger-desc"><i class="ledger-icon lavender">↙</i><span><b>Parcela de crédito</b><small>Rafael Lima • 64718</small></span></span></td><td>Crédito</td><td>13 out 2026, 09:18</td><td><span class="pill pill-green">Entrada</span></td><td class="money-in">R$ 487,90</td><td><span class="pill pill-green">● Concluída</span></td><td>···</td></tr>
            <tr data-type="Saída" data-status="Em análise"><td><input type="checkbox"></td><td><span class="ledger-desc"><i class="ledger-icon sand">↗</i><span><b>Solicitação de resgate</b><small>Carla Mendes • 64468</small></span></span></td><td>Investimentos</td><td>12 out 2026, 16:05</td><td><span class="pill pill-red">Saída</span></td><td class="money-out">R$ 1.200,00</td><td><span class="pill pill-yellow">● Em análise</span></td><td>···</td></tr>
            <tr data-type="Saída" data-status="Concluída"><td><input type="checkbox"></td><td><span class="ledger-desc"><i class="ledger-icon lavender">↗</i><span><b>Tarifa de serviço</b><small>Conta digital • 61592</small></span></span></td><td>Tarifas</td><td>12 out 2026, 11:36</td><td><span class="pill pill-red">Saída</span></td><td class="money-out">R$ 19,90</td><td><span class="pill pill-green">● Concluída</span></td><td>···</td></tr>
            <tr data-type="Entrada" data-status="Agendada"><td><input type="checkbox"></td><td><span class="ledger-desc"><i class="ledger-icon mint">↙</i><span><b>Transferência recebida</b><small>Lucas Almeida • 64597</small></span></span></td><td>Transferências</td><td>14 out 2026, 08:30</td><td><span class="pill pill-green">Entrada</span></td><td class="money-in">R$ 860,00</td><td><span class="pill pill-blue">● Agendada</span></td><td>···</td></tr>
            <tr data-type="Saída" data-status="Concluída"><td><input type="checkbox"></td><td><span class="ledger-desc"><i class="ledger-icon sand">↗</i><span><b>Pagamento de boleto</b><small>Fernanda Alves • 64396</small></span></span></td><td>Pagamentos</td><td>11 out 2026, 17:25</td><td><span class="pill pill-red">Saída</span></td><td class="money-out">R$ 342,70</td><td><span class="pill pill-green">● Concluída</span></td><td>···</td></tr>
          </tbody></table></div><div class="table-footer"><span id="tableSummary">Exibindo 6 de 128 registros</span><div class="pagination"><button disabled>‹</button><button class="current">1</button><button>2</button><button>3</button><span>…</span><button>⌄</button><button>›</button></div></div></article>
        </section>

        <!-- RESGATE -->
        <section class="view" id="view-investment">
          <div class="page-heading heading-with-actions"><div><p class="eyebrow">INVESTIMENTOS · LIQUIDAÇÃO</p><h1>Resgate de investimento</h1><p class="subtitle">Confira as informações da aplicação e estime os impostos antes de registrar a solicitação.</p></div><button class="btn btn-light" id="redemptionHistory">◷ Histórico de resgates</button></div>
          <div class="investment-layout">
            <form class="panel redemption-form" id="redemptionForm"><div class="steps"><span class="step active"><i>1</i>Aplicação</span><b></b><span class="step"><i>2</i>Conferência</span><b></b><span class="step"><i>3</i>Confirmação</span></div><h2>Qual investimento deseja resgatar?</h2><p class="field-hint">Selecione o produto para visualizar a regra de tributação aplicável.</p><div class="product-options"><label class="product-option selected"><input type="radio" name="product" value="CDB" checked><span><b>CDB</b><small>Com incidência de IR</small></span></label><label class="product-option"><input type="radio" name="product" value="LCI"><span><b>LCI</b><small>Isento de IR¹</small></span></label><label class="product-option"><input type="radio" name="product" value="LCA"><span><b>LCA</b><small>Isento de IR¹</small></span></label></div>
            <label class="field full-field">Aplicação vinculada *<select id="linkedInvestment"><option>Investimento 003981 • CDB liquidez diária</option><option>Investimento 004125 • CDB pré-fixado</option><option>Investimento 002876 • LCI</option></select></label><div class="field-grid"><label class="field">Valor total do resgate (R$) *<input id="grossValue" type="number" min="0" step="0.01" value="12480.00" required></label><label class="field">Rendimento bruto (R$) *<input id="profitValue" type="number" min="0" step="0.01" value="1240.00" required></label><label class="field">Dias corridos aplicado *<input id="daysApplied" type="number" min="1" value="240" required></label><label class="field">Data do resgate<input type="date" id="redemptionDate" value="2026-10-13"></label></div><div class="form-footer investment-footer"><small>ⓘ Cálculo demonstrativo para conferência.</small><button type="submit" class="btn btn-primary">Calcular tributação →</button></div></form>
            <div class="investment-aside"><article class="tax-card"><div class="tax-card-top"><div><h2>Resumo do resgate</h2><p>Estimativa de imposto sobre o rendimento informado.</p></div><span class="pill pill-green" id="selectedProductPill">CDB selecionado</span></div><div class="tax-rate"><strong id="taxRate">20%</strong><span>IR estimado<br><b id="taxAmount">R$ 248,00</b></span></div><div class="tax-lines"><div><span>Valor total do resgate</span><b id="taxGross">R$ 12.480,00</b></div><div><span>Rendimento bruto</span><b id="taxProfit">R$ 1.240,00</b></div><div><span>Imposto de renda estimado</span><b id="taxDeduction">− R$ 248,00</b></div><div class="net-line"><span>Valor líquido estimado</span><strong id="netValue">R$ 12.232,00</strong></div></div><div class="tax-note"><b>Regra aplicada:</b> para CDB, a alíquota de referência diminui conforme o prazo. O IR é calculado sobre o rendimento bruto informado, não sobre o principal.</div></article><article class="panel tax-table"><div class="panel-heading"><div><h2>Tabela de alíquotas de referência</h2><p>CDB · tributação regressiva ilustrativa</p></div><span class="pill pill-blue">ⓘ</span></div><table><thead><tr><th>TEMPO APLICADO</th><th>ALÍQUOTA</th></tr></thead><tbody><tr><td>Até 180 dias</td><td>22,5%</td></tr><tr class="highlight-row"><td>181 a 360 dias</td><td>20,0%</td></tr><tr><td>361 a 720 dias</td><td>17,5%</td></tr><tr><td>Acima de 720 dias</td><td>15,0%</td></tr></tbody></table><small>¹ LCI e LCA são apresentadas como isentas de IR nesta simulação. Consulte as regras vigentes e as condições do produto.</small></article></div>
          </div>
        </section>
        <footer class="site-footer">Nexo Fintech • Protótipo acadêmico de interface desktop e responsiva • Dados fictícios para demonstração</footer>
      </div>
    </main>
  </div>
  <div class="toast" id="toast" role="status" aria-live="polite"></div>
  <script src="js/app.js"></script>
</body>
</html>

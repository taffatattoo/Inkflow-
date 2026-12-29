# InkFlow — versão 2.140

## Correção — isolamento das notificações de tatuagem e eventos (v2.140)
- A Central de mensagens ignora explicitamente todos os registros marcados como evento/compromisso pessoal. Eles não geram lembretes de preparação, anamnese, sessão ou WhatsApp.
- Agendamentos de tatuagem são gravados explicitamente com `isEvent: false`, preservando a identificação usada pela Central de mensagens.
- Mantida a rotina original de cálculo de lembretes da v2.129: regras ativas, datas de envio e exclusões continuam funcionando como antes.
- Alteração restrita ao filtro de tarefas da Central de mensagens e à identificação do registro de tatuagem no salvamento.
- Atualizado o cache do PWA para `v2-140`.

# InkFlow — versão 2.139

## Correção — botão de confirmação da Agenda (v2.139)
- O botão inferior “Adicionar agendamento” agora aponta explicitamente para o formulário `appointmentForm`, evitando perda da associação do botão com o formulário em layouts móveis.
- Adicionada uma ponte de clique que solicita o envio do formulário correto, acionando a rotina de salvamento existente para tatuagem ou evento/compromisso.
- Mantidas as validações e a separação dos campos das duas modalidades.
- Alteração restrita ao botão de confirmação e ao formulário da Agenda; nenhuma outra tela foi modificada intencionalmente.
- Atualizado o cache do PWA para `v2-139`.

## Ajuste pontual — formulário Adicionar horário (v2.135)
- Ocultada visualmente a barra de rolagem do formulário nas duas modalidades: agendamento de tatuagem e evento/compromisso. A rolagem por toque continua funcionando.
- Corrigida a largura dos campos de data nas duas modalidades para respeitar a largura interna do modal no iPhone.
- Mantidas as demais telas, estilos e funcionalidades da v2.134.
- Atualizado o cache do PWA para `v2-135`.

# InkFlow — versão 2.122

## Correção — separação da Central de mensagens (v2.122)
- A aba Mensagens foi removida de dentro do menu Clientes.
- O menu Clientes mantém somente as abas Clientes e Sessões.
- Mensagens agora é uma página independente, acessada diretamente pela navegação inferior.
- A Central de mensagens mantém suas abas internas: Mensagens pendentes, Automações e Modelos.
- Atualizado o cache do PWA para `v2-122`.

# InkFlow — versão 2.106

## Atualização — equipe de tatuadores em lista compacta (v2.106)
- A equipe de tatuadores passou a usar uma lista compacta, com colunas para tatuador, repasse e ações.
- No celular, as linhas mantêm nome e modelo de repasse à esquerda e ações alinhadas à direita, reduzindo a altura de cada profissional.
- Registrar pagamento e editar ficam como ações diretas; ocultar, reativar e excluir ficam no menu de três pontos.
- Mantidas as ações e regras existentes de cadastro, edição, pagamento, arquivamento e exclusão lógica.
- Atualizada a versão do cache do PWA para `v2-106`.

# InkFlow — versão 2.106

## Atualização — Visão geral inicial com gráfico financeiro unificado (v2.104)
- A tela inicial agora utiliza o mesmo gráfico “Receitas x despesas” da aba Financeiro > Visão geral, com barras diárias no modo Mês e mensais no modo Ano.
- O gráfico mantém a interação de toque/arraste no celular e hover no desktop para exibir receitas e despesas do ponto selecionado.
- Incluído seletor de período independente na tela inicial, com opções Mês e Ano e navegação entre períodos.
- O seletor fica abaixo dos botões de privacidade e novo agendamento, ocupando a largura disponível equivalente ao conjunto dos botões acima.
- Incluído “Valor previsto de recebimento · Agenda” acima dos indicadores financeiros, no mesmo padrão da visão geral do Financeiro.
- Os filtros da tela inicial não alteram “Próximos agendamentos” nem “Atividade recente”.
- Atualizada a versão do cache do PWA para `v2-104`.


## Ajuste — formato das datas nos agrupamentos de lançamentos (v2.103)
- Corrigida a exibição dos cabeçalhos de data na lista de lançamentos.
- As datas continuam agrupadas pela data efetiva do pagamento quando pago, mas agora aparecem no padrão localizado `24 out, 2026`, em vez do formato ISO `2026-10-19`.
- Atualizada a versão do cache do PWA para `v2-103`.

## Correção — data efetiva do pagamento na lista e nos relatórios (v2.102)
- Lançamentos pagos passam a usar a data registrada em “Data em que pagou” para agrupamento, ordenação e filtros por período.
- A listagem mostra a data efetiva do pagamento, em vez do vencimento original.
- Relatórios que utilizam o filtro de período financeiro também consideram a data efetiva do pagamento.
- O vencimento original permanece preservado para restaurar a conta ao desfazer o pagamento.

# InkFlow — versão 2.101

## Correção — destaque salmão em lançamentos pendentes no celular (v2.101)
- Corrigida a identificação do status “Pendente”, independentemente de maiúsculas/minúsculas.
- O fundo salmão suave (`#FFF1EC`) agora é aplicado às despesas pendentes na lista agrupada por data e nos cartões da visualização móvel.
- Ao confirmar o pagamento, o destaque é removido e o lançamento retorna ao fundo padrão.
- Receitas e despesas já pagas permanecem sem destaque.
- Atualizada a versão do cache do PWA para evitar que o navegador mantenha os arquivos antigos.

# InkFlow — versão 2.100

## Atualização — destaque visual para despesas pendentes (v2.100)
- Despesas com status “Pendente” recebem fundo salmão suave (`#FFF1EC`) em toda a linha na aba Lançamentos.
- O destaque também aparece nos cartões de lançamento no celular.
- Ao registrar o pagamento, a linha retorna automaticamente ao fundo padrão.
- Receitas e lançamentos já pagos/recebidos permanecem com a aparência atual.
- Nenhuma regra financeira ou dado foi alterado; a mudança é exclusivamente visual.


## Atualização — posição persistente da navegação financeira (v2.99)
- A faixa horizontal preserva a posição ao selecionar outra aba do Financeiro.
- A restauração é instantânea, sem animação de retorno ao início.
- O conteúdo da aba muda sem reiniciar a posição da navegação.
- Nenhuma funcionalidade das abas foi alterada.

# InkFlow — versão 2.98

## Atualização — simplificação da Visão geral financeira (v2.98)
- Removido o painel “Separação financeira” da aba Visão geral.
- Removido o painel “Saldos por conta”, pois essa informação já está disponível na aba Contas.
- O gráfico de receitas x despesas agora ocupa toda a largura disponível, sem deixar uma coluna vazia.
- Nenhum lançamento, saldo ou cadastro foi alterado; a atualização remove apenas os dois blocos visuais redundantes.

## Observação
Protótipo demonstrativo. Recursos que dependem de backend, banco de dados, sincronização ou integrações externas ainda precisam ser implementados para produção.

---

# InkFlow — versão 2.95

## Atualização — compactação e rolagem da grade semanal (v2.95)
- Reduzida a altura de cada faixa horária em 40%: de 34px para 20,4px.
- Mantida a proporção dos blocos de agendamento em relação ao horário de início e término.
- Ajustada a área de rolagem vertical para evitar o efeito de retorno elástico que escondia as últimas linhas no iPhone.
- Acrescentado espaço de segurança no fim da rolagem para permitir alcançar e visualizar os últimos horários.

# InkFlow — versão 2.94

## Atualização — grade semanal compacta da Agenda (v2.94)
- Ajustada a grade semanal para exibir os sete dias da semana simultaneamente na largura da tela do celular, sem rolagem horizontal.
- Reduzida a largura da coluna de horários e distribuído o espaço restante igualmente entre os sete dias.
- Reduzida a altura de cada faixa horária de 52px para 34px, deixando a grade mais compacta e permitindo visualizar mais horários de uma só vez.
- Mantida a rolagem vertical para consultar as 24 horas do dia.
- Os blocos dos agendamentos continuam ocupando proporcionalmente o intervalo entre início e término.

# InkFlow — versão 2.93

## Atualização — refinamento da Agenda
- Ajustado o alinhamento vertical do seletor Dia/Semana/Mês para manter a mesma altura e centralização nas três visualizações.
- Padronizada a altura do seletor e dos botões internos, reduzindo pequenas diferenças visuais durante a troca de visualização.
- Removidos os prefixos “Dia:”, “Semana:” e “Mês:” do título do período.
- No modo Dia, é exibida somente a data (ex.: “26 de dezembro de 2026”).
- No modo Semana, é exibido somente o intervalo da semana.
- No modo Mês, é exibido somente o mês e o ano.

## Observação
Protótipo demonstrativo. Recursos que dependem de backend, banco de dados, sincronização ou integrações externas ainda precisam ser implementados para produção.


## Atualização — grade fixa da Agenda (v2.90)
- Corrigida a diferença de posicionamento causada por estilos exclusivos do modo Dia (`.agenda-date-strip`) que alteravam o espaçamento superior, o título e os controles do cabeçalho.
- As três visualizações agora usam alturas e margens explicitamente iguais para o cabeçalho “Agenda”, a área do olho/novo agendamento e a faixa de período.
- O botão de privacidade mantém largura fixa e o texto auxiliar fica oculto para evitar variação horizontal.
- Ajustes responsivos aplicados em conjunto para celular e desktop, sem alterar a lógica da agenda.


## v2.90
- Corrigido o texto literal `\n` que aparecia acima do cabeçalho da aplicação. A quebra de linha agora é um caractere real do HTML, evitando que seja renderizada na tela.


## Atualização — filtros uniformes em Análises (v2.91)
- Padronizada a altura dos controles de ambiente e período na aba Análises.
- Ajustadas as proporções entre o seletor de ambiente e a navegação de período para uma composição mais equilibrada em telas móveis e desktop.
- Removida a seta/chevron ao lado do período (ano/mês); o botão continua abrindo as opções de período ao ser tocado.
- Mantidas as setas laterais para navegar para o período anterior e seguinte.

## Atualização — nova visualização de Lançamentos (v2.92)
- A lista agora é agrupada por data, com o dia aparecendo como divisor antes dos lançamentos correspondentes.
- Cada lançamento exibe um ícone circular associado à categoria, descrição, conta utilizada, ambiente e status.
- Valores permanecem alinhados à direita, com destaque visual para receitas e despesas.
- Mantidos os filtros existentes, a abertura do lançamento ao tocar na linha, edição, exclusão, confirmação/desfazimento de pagamento e ações por deslize no celular.
- Alteração restrita à apresentação da aba Lançamentos; demais telas e dados demonstrativos foram preservados.

## Atualização — Agenda semanal com horários completos (v2.93)
- A visualização semanal agora apresenta a grade completa de 00h a 23h, sem limitar a agenda ao intervalo das 09h às 19h.
- A grade permite rolagem vertical para consultar todos os horários e rolagem horizontal em telas estreitas para visualizar os sete dias.
- Cada agendamento é exibido como um bloco contínuo, com altura proporcional ao intervalo entre início e término. Exemplo: um atendimento das 09h às 12h ocupa visualmente as três horas completas.
- Os blocos mostram o nome do cliente e o intervalo de horário; tocar no bloco abre os detalhes do agendamento.
- Quando um agendamento não possui horário final válido, o protótipo utiliza uma hora como duração visual padrão.

## Observação
A visualização utiliza os horários registrados nos agendamentos do protótipo. A sincronização multiusuário e demais recursos de produção continuam dependendo do backend.


## Atualização — filtros de despesas fixas em linha (v2.96)
- Os três filtros “Estúdio + Pessoal”, “Somente estúdio” e “Somente pessoal” agora ficam lado a lado em uma única linha.
- Os botões têm larguras iguais, altura uniforme e texto centralizado, com quebra de linha interna quando necessário em telas estreitas.
- Mantida a seleção e a filtragem existentes; alteração restrita à apresentação desses controles.

## Atualização — gráfico interativo de receitas x despesas (v2.97)
- Na Visão geral do Financeiro, o gráfico agora acompanha o período selecionado no controle superior: Mês ou Ano.
- No modo Mês, o eixo apresenta todos os dias do mês selecionado; no modo Ano, apresenta janeiro a dezembro.
- Cada período mostra barras pareadas de receitas e despesas, calculadas a partir dos lançamentos registrados no protótipo e respeitando o filtro de ambiente (Todos, Estúdio ou Pessoal).
- Removido o seletor interno “Últimos 6 meses”; a navegação e a seleção de período ficam concentradas no controle superior.
- No celular, tocar e deslizar o dedo pelo gráfico atualiza uma pequena dica com a data/mês e os totais de receitas e despesas. No computador, o mesmo detalhe acompanha o mouse.
- Valores de moedas diferentes são apresentados separadamente na dica, sem conversão ou soma entre moedas. A escala das barras usa os lançamentos em reais (BRL), para não comparar moedas incompatíveis.
- O gráfico é demonstrativo e utiliza os lançamentos existentes na sessão do protótipo; persistência e sincronização entre dispositivos dependem do backend da versão de produção.


## Atualização — data efetiva do pagamento (v2.102)
- Ao confirmar o pagamento de uma despesa, a data principal do lançamento passa a ser a data informada no campo “Data em que pagou”.
- Relatórios e listagens que utilizam a data do lançamento passam a refletir o dia efetivo do pagamento, facilitando a conferência do histórico.
- A data original de vencimento é preservada internamente como referência. Se o pagamento for desfeito, o lançamento volta para pendente e recupera a data original.
- A conta utilizada e o valor efetivamente pago continuam registrados nos dados do pagamento.


## Atualização — organização da equipe de tatuadores (v2.105)
- A seção “Equipe de tatuadores” recebeu uma organização visual responsiva, com cabeçalho separado e botão de cadastro em largura total no celular.
- Cada profissional agora aparece em um bloco com nome e modelo de repasse agrupados, seguido por ações alinhadas em grade consistente.
- Os botões de editar, registrar pagamento, ocultar/reativar e excluir mantêm suas ações originais; nenhum dado ou fluxo financeiro foi alterado.
- A lista de profissionais arquivados segue o mesmo padrão visual.


## v2.107
- Recebimentos dos tatuadores: removidas as colunas Modelo e Faturamento recebido.
- Lista compacta com nome, repasse efetivamente recebido no período e botão Registrar.
- Filtro de mês/ano com setas para navegar entre períodos; totais e histórico acompanham o período selecionado.
- Filtro de moeda preservado; layout responsivo sem rolagem horizontal na lista.


## v2.108
- Padronizados os filtros de Recebimentos dos tatuadores: seletor de moeda e período lado a lado, com mesma altura.
- Período exibido como botão clicável entre setas; abre modal padrão para escolher Mês ou Ano.
- Navegação por setas mantém o modo selecionado e atualiza os valores do período.


## v2.109

- Ajustados os filtros de recebimentos dos tatuadores no celular: seletor de moeda mais estreito e seletor de período mais largo.
- Ambos os controles têm a mesma altura.
- Botões de navegação do período dimensionados para manter o mês/ano legível, centralizado e sem recorte indevido.
- Atualizada a versão do cache do PWA.


## v2.110
- Reconstruído o controle de período dos recebimentos de tatuadores com setas de largura fixa e botão central flexível.
- Mês exibido abreviado em uma única linha (ex.: “dez 2026”); nunca quebra para a linha de baixo.
- Filtro de moeda e período mantidos lado a lado, com a mesma altura; período abre o seletor Mês/Ano ao tocar no texto.
- Mantida a navegação por setas e os cálculos existentes.


## v2.111
- Corrigido definitivamente o filtro de período em Tatuadores: layout flexível com setas de largura fixa e botão central expansível.
- Texto do período permanece em uma linha, centralizado e com reticências quando necessário.
- Cache PWA atualizado para v2-111.


## v2.113 — revisão da tela inicial
- Mantida a faixa de seleção de período (Mês/Ano) logo abaixo do cabeçalho com os botões de olho e novo agendamento.
- Mantido o cartão de Valor previsto de recebimento · Agenda acima dos indicadores financeiros.
- O gráfico da tela inicial reutiliza o mesmo renderizador do gráfico Receitas x despesas da Visão geral do Financeiro.
- A seleção de período afeta os indicadores financeiros e o gráfico; Próximos agendamentos e Atividade recente permanecem independentes.
- Ajustes de responsividade para o filtro permanecer em uma única linha no celular.
- Cache do PWA atualizado para v2.113.


## v2.113
- Central de mensagens reformulada como central de lembretes e modelos; removida a simulação de conversas.
- Avisos demonstrativos vinculados aos agendamentos e ações para abrir o WhatsApp com texto pré-preenchido.
- Modelos para lembrete, preparação, anamnese, cuidados pós-tatuagem, aniversário e mensagem personalizada.


Versão 2.114: restaura exclusivamente a Central de mensagens da v2.102 corrigido (pendentes, automações, modelos, histórico e preparação manual no WhatsApp). As demais telas foram preservadas a partir da v2.113.

## v2.114 — Central de mensagens restaurada
- Central de mensagens recuperada da v2.102 corrigido: Mensagens pendentes, Automações, Modelos e Histórico.
- Reativados editar regras/modelos, ativar/desativar automações, preparar mensagem no WhatsApp e mensagem personalizada.
- Mantida a v2.113 como base; nenhuma outra tela foi intencionalmente alterada.
- Cache do PWA atualizado para v2.114.


## v2.116 — Busca de clientes no agendamento
- O campo “Nome ou descrição” agora sugere clientes já cadastrados conforme o usuário digita.
- Ao selecionar um cliente, o WhatsApp cadastrado é preenchido automaticamente.
- O identificador do cliente selecionado fica vinculado ao agendamento; ainda é possível digitar um nome/descrição livre sem selecionar cadastro.
- Alteração restrita ao formulário e salvamento de agendamentos; demais telas preservadas a partir da v2.114.
- Cache do PWA atualizado para v2.116.


## v2.117 — Central de mensagens
- Removida a aba Histórico e a gravação de mensagens preparadas.
- Cada notificação pode ser excluída individualmente com confirmação.
- No celular, deslizar a notificação para a esquerda revela somente a ação Excluir.
- A exclusão fica salva localmente e não interfere nos demais avisos da mesma sessão ou de outras sessões.
- Abertura do WhatsApp continua exigindo envio manual pelo usuário.
- Nenhuma outra tela foi alterada intencionalmente.


## v2.118 — organização do menu Clientes
- Mensagens removida do menu lateral e do menu Mais.
- Criada aba Mensagens dentro do menu Clientes, ao lado da aba Clientes.
- Mantidas as abas internas Pendentes, Automações e Modelos, além das ações de abrir WhatsApp e excluir notificação.
- Contador de mensagens pendentes exibido na aba.
- Rotas antigas para Mensagens redirecionam para Clientes > Mensagens.
- Cache PWA atualizado para v2.118.
- Nenhuma outra tela foi intencionalmente alterada.


## v2.119 — Clientes, Mensagens e Sessões
- Sessões removida do menu lateral e incorporada como terceira aba dentro de Clientes.
- Clientes agora possui três abas: Clientes, Mensagens e Sessões.
- Navegação visual usa botões quadrados no mesmo padrão da faixa do Financeiro.
- Sessões continua sendo alimentada pela Agenda e mantém busca, filtros e detalhes.
- Mensagens mantém pendentes, automações, modelos, WhatsApp e exclusão individual.
- Rotas antigas de Sessões e Mensagens redirecionam para a aba correspondente em Clientes.
- Nenhuma outra tela foi intencionalmente alterada.
- Cache PWA atualizado para v2.119.


## v2.120 — Tatuadores dentro do Financeiro
- Tatuadores removido do menu lateral e do menu Mais.
- Criada aba Tatuadores na navegação do Financeiro, mantendo conteúdo, cadastros, acordos, moedas, filtros e repasses.
- A antiga rota de Tatuadores redireciona para Financeiro > Tatuadores.
- Sessões removida também do menu Mais.
- Nenhuma outra tela foi intencionalmente alterada.
- Cache PWA atualizado para v2.120.


## v2.121 — Mensagens na navegação inferior
- Substituído o botão “Mais” da barra inferior por “Mensagens”, com ícone de conversa.
- O atalho abre diretamente Clientes > Mensagens, preservando as abas Pendentes, Automações e Modelos.
- O botão Mensagens fica destacado como ativo quando essa aba está aberta.
- O menu lateral e o restante das telas foram preservados.
- Atualizado o cache PWA para v2.121.


## v2.123
- Aba Tatuadores reposicionada após Despesas fixas e antes de Contas atrasadas no Financeiro.
- Indicador visual (ponto) na navegação inferior de Mensagens quando houver avisos pendentes.
- Ícones SVG atualizados nas abas Clientes e Sessões.


## v2.124
- Exclusão de notificações com animação de deslizamento e desaparecimento gradual; os itens seguintes ocupam o espaço suavemente.
- Mensagem breve de confirmação após a exclusão. Respeita a preferência do dispositivo por movimento reduzido.


## v2.125
- Indicador vermelho de mensagens pendentes atualizado dinamicamente na navegação inferior. Aparece com uma ou mais notificações e some quando não houver nenhuma.
- Corrigida a classe estática incorreta; o estado visual agora é atualizado pelo JavaScript a cada renderização.


## v2.126
- Na lista de clientes, tocar em qualquer área da linha abre o perfil completo.
- Removido o botão redundante “Ver perfil”.
- Perfil do cliente ganhou ação “Editar cadastro”, com formulário preenchido e preservação do histórico e dos dados relacionados.


## v2.127
- Ao fechar a edição de cadastro do cliente com alterações não salvas, o sistema pergunta se deseja salvar. Confirmando, salva; cancelando, descarta e fecha. Se não confirmar, permanece na edição.
- Removido o botão inferior “Fechar” do perfil do cliente; o X do cabeçalho permanece.


## v2.128
- Cadastro de clientes: CPF passa a ser único. A validação compara somente os números, ignorando pontos, traços e espaços, e também funciona ao editar um cadastro. Se já existir outro cliente com o mesmo CPF, o salvamento é bloqueado e o sistema informa o cadastro correspondente. CPFs vazios continuam permitidos.


## v2.129
- Validação de CPF duplicado enquanto digita, com aviso inline abaixo do campo e identificação do cliente já cadastrado. Botão de cadastro/edição bloqueado enquanto houver duplicidade; ao corrigir, aviso desaparece e botão é liberado. Validação mantida no salvamento.


## v2.130
- Agenda: o formulário de adicionar horário agora permite alternar entre agendamento de tatuagem e evento/compromisso. Eventos têm título, data, horário, cor, ícone e descrição.
- Recorrência de eventos semanal, mensal ou anual, com seleção de dias da semana, término por data ou quantidade de ocorrências (limite demonstrativo de 2 anos quando sem término).
- Eventos aparecem na agenda mensal, semanal e diária e ficam fora das sessões de tatuagem e dos cálculos financeiros.


## v2.131
- Ajustes visuais somente no formulário da Agenda: seletor de tipo em duas colunas iguais, estados ativo/inativo consistentes e textos auxiliares removidos.
- Campos de data e horário limitados à largura disponível no iPhone, sem extrapolar o modal.
- Em orientação paisagem, a interface mantém largura de celular em pé. A rotação física do aparelho não pode ser bloqueada de forma confiável por uma PWA/web app.


## v2.132 — Ajustes no formulário de evento/compromisso
- O campo “Cor na agenda” de eventos agora usa a mesma paleta visual de 15 cores do agendamento de tatuagem.
- A cor selecionada é salva no evento e reaparece corretamente ao editar.
- Ajustados os campos de data e horário no formulário de evento para caberem na largura do iPhone, sem corte lateral.
- Alteração restrita ao formulário de evento/compromisso da Agenda; demais telas preservadas.


## v2.134 — Recuperação visual e correção do formulário da Agenda
- Baseada diretamente na v2.132 para recuperar o visual anterior e preservar as demais telas.
- Ajustado somente o modal “Adicionar horário”: cabeçalho e ações permanecem visíveis, enquanto o conteúdo do formulário rola internamente.
- Campos de data/horário e paleta de cores limitados à largura disponível no iPhone.
- Botões “Agendamento de tatuagem” e “Evento / compromisso” mantidos em duas colunas iguais, com texto ajustável.
- Removida a regra especial que alterava o layout geral em orientação paisagem. A PWA não consegue bloquear fisicamente a rotação no iOS; nenhuma tela global foi redimensionada para simular esse bloqueio.


## v2.137 — formulários independentes da Agenda
- Ao alternar entre Agendamento de tatuagem e Evento/compromisso, os campos da modalidade inativa ficam desabilitados.
- A validação do navegador considera somente os campos da modalidade escolhida, evitando que campos obrigatórios ocultos bloqueiem o botão de confirmação.
- Removido o redirecionamento artificial do clique do botão; o formulário usa o envio nativo e seu manipulador de salvamento.
- Ao editar evento, somente os campos do evento ficam ativos.


## v2.138 — correção do botão de salvar na Agenda
- Formulário da Agenda usa `novalidate` para impedir que a validação nativa bloqueie silenciosamente o envio por campos da modalidade oculta.
- Validação explícita e independente: evento exige título e data; agendamento de tatuagem exige nome/descrição e data.
- Mantida a separação dos campos entre tatuagem e evento/compromisso.
- Cache do PWA atualizado para forçar a instalação dos arquivos desta versão.

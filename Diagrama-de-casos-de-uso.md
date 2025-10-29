<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação do Sistema - CheckPills</h1>
<h2>Projeto e Desenvolvimento de Sistemas II</h2>
<p><strong>Curso:</strong> Tecnologia em Análise e Desenvolvimento de Sistemas</p>
<hr>
<h1>1. Diagrama de Casos de Uso</h1>
<p>Os casos de uso descrevem o comportamento básico do sistema no contexto de gerenciamento de medicamentos por múltiplos perfis de usuários.</p>
<pre><code class="language-mermaid">graph LR
    U((Usuário))
    
    subgraph Sistema["Sistema de Gerenciamento de Medicamentos"]
        UC1[Gerenciar medicamentos]
        UC2[Gerenciar perfis]
        UC3[Gerenciar doses]
        UC4[Configurar aplicativo]
        UC5[Visualizar onboarding]
    end
    
    U --&gt; UC1
    U --&gt; UC2
    U --&gt; UC3
    U --&gt; UC4
    U --&gt; UC5
</code></pre>
<h2>1.1. Atores</h2>
<h3>Usuário</h3>
<p>Pessoa que utiliza o aplicativo móvel para gerenciar medicamentos. Pode ser um paciente que gerencia seus próprios medicamentos, um cuidador responsável por administrar medicamentos de outras pessoas (familiares, pacientes sob cuidado), ou um profissional de saúde que acompanha tratamentos. O usuário possui acesso irrestrito a todas as funcionalidades do sistema, incluindo criação de múltiplos perfis, cadastro de medicamentos, registro de doses administradas, configuração de notificações e personalização da interface. Não existem níveis de permissão ou restrições de acesso dentro do aplicativo.</p>
<h2>1.2. Descrição dos Casos de Uso</h2>
<h3>1.2.1. UC01 - Gerenciar Medicamentos</h3>

Campo | Descrição
-- | --
Objetivo | Permitir ao usuário cadastrar, visualizar, editar, excluir e compartilhar informações de medicamentos associados a perfis específicos.
Descrição | Este caso de uso engloba todas as operações relacionadas ao gerenciamento do ciclo de vida dos medicamentos no sistema. O usuário pode adicionar novos medicamentos informando dados como nome, tipo, dosagem, horários de administração, duração do tratamento e configurações de notificação, sempre associando a um perfil específico. Pode visualizar a lista completa de medicamentos organizados por perfil, editar informações de medicamentos existentes (incluindo alteração do perfil associado), excluir medicamentos que não são mais necessários e gerar textos formatados para compartilhamento via aplicativos de mensagem.
Atores | Usuário
Pré-condição | O aplicativo está instalado e iniciado. Para cadastrar medicamentos, deve existir ao menos um perfil no sistema (criado automaticamente no primeiro acesso se necessário).
Pós-condição | Medicamentos são criados, atualizados, removidos ou compartilhados conforme solicitado, com todas as informações persistidas no banco de dados SQLite local e refletidas imediatamente na interface.
Fluxo principal | 1. Usuário acessa a tela inicial do aplicativo<br>2. Sistema exibe lista de medicamentos do perfil ativo<br>3. Usuário seleciona ação desejada (adicionar, editar, excluir, compartilhar)<br>4. Sistema executa operação e atualiza interface
Fluxos alternativos | - Se não houver perfis cadastrados, sistema cria perfil padrão "Perfil Principal" automaticamente<br>- Se não houver medicamentos cadastrados, sistema exibe estado vazio com sugestão de adicionar primeiro medicamento


<hr>

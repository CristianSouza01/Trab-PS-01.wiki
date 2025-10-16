# UC002 – Solicita Afiliação (Voluntário)
## 1. Objetivo

Permitir que uma pessoa física (CPF) ou jurídica (CNPJ) solicite afiliação à Rede Mais Social, informando dados pessoais/organizacionais, perfil, habilidades/interesses e aceitando o termo de compromisso. Após o envio, a solicitação será validada via e-mail e aguardará aprovação.

## 2. Tela 0 – Página Inicial

Elementos:

Apresentação da plataforma.

Botões:

“Quero ser Voluntário”

“Sou ONG”

Links: Termos de Uso, Política de Privacidade (LGPD).

Ação:
Clicar em “Quero ser Voluntário” inicia UC002.

## 3. Tela 1 – Escolha do Tipo de Afiliação

Opções:

Pessoa Física (CPF)

Pessoa Jurídica (CNPJ)

Ação do usuário:
Selecionar o tipo de afiliação.
Resultado: O sistema direciona para a tela apropriada (CPF ou CNPJ).

## 4. Tela 2A – Iniciar Afiliação (Pessoa Física)

Campos:

E-mail *

CPF *

Ações do sistema:

Validar formatos.

Verificar duplicidade (e-mail ou CPF já existente).

Controles:
Continuar | Voltar

Mensagens de erro:
“Já existe solicitação com este CPF/e-mail. Contate o suporte.”

## 5. Tela 2B – Iniciar Afiliação (Pessoa Jurídica)

Campos:

E-mail *

CNPJ *

Ações do sistema:

Validar formato e dígito verificador.

Verificar duplicidade.

Controles:
Continuar | Voltar

Mensagens de erro:
“Já existe solicitação com este CNPJ/e-mail. Contate o suporte.”

## 6. Tela 3 – Identificação (Pessoa Física)

Campos:

Nome completo *

Sexo

Data de nascimento *

Nacionalidade *

Endereço residencial completo *

Endereço comercial (opcional)

Profissão

Controles:
Voltar | Próximo
Indicador de progresso: “Etapa 2 de 6”

Validações:
Campos obrigatórios e formatos válidos.

## 7. Tela 3B – Identificação (Pessoa Jurídica)

Campos da organização:

Razão Social *

Nome Fantasia (opcional)

Endereço completo *

Área de atuação / Categoria *

Representante Legal:

Nome completo *

E-mail *

Documento do representante (CPF/RG) *

Upload obrigatório (conforme regras RN4/RN5):

Certidão negativa de probidade administrativa *

Certidão de inelegibilidade *

Controles:
Voltar | Próximo
Indicador de progresso: “Etapa 2 de 6”

Validações:
Todos os campos obrigatórios e anexos devem ser preenchidos.

## 8. Tela 4 – Perfil, Habilidades e Interesses

Importante: Habilidades e interesses são seleção de listas pré-definidas pelo sistema com base nas ONGs cadastradas (não são campos de texto).

Campos:

Habilidades (multi-seleção) + nível (iniciante/intermediário/avançado)

Interesses / áreas de atuação (multi-seleção)

Disponibilidade (dias da semana + períodos)

Localização de atuação (cidade/CEP)

Raio de deslocamento (ex: até 10 km ou remoto)

Controles:
Voltar | Próximo
Indicador de progresso: “Etapa 3 de 6”

Validações:
Pelo menos 1 habilidade e 1 interesse selecionados.

## 9. Tela 5 – Termo de Compromisso

Conteúdo:

Exibição do termo completo (versão atual).

Lista de itens do termo (obrigações do voluntário), com marcações individuais:

 Cumprir horários acordados.

 Agir com ética e respeito.

 Manter confidencialidade das informações.

(Outros itens conforme regras do sistema.)

Aceite final:

Checkbox: “Declaro que li e aceito todos os itens acima.”

LGPD separada:

Checkbox: “Autorizo o uso dos meus dados conforme a Política de Privacidade.”

Ações:

Aceitar → Prossegue.

Recusar → Encerrar processo (situação “Bloqueado”).

Controles:
Voltar | Aceitar

## 10. Tela 6 – Verifique seu E-mail

Mensagem:
“Enviamos um link para validar seu e-mail. O link é válido por 24h.”

Botões:

Reenviar link (disponível após 60s)

Alterar e-mail

Voltar à página inicial

Ação do usuário:
Abrir e-mail e clicar no link de validação.

## 11. Tela 7 – E-mail Validado / Aguardando Aprovação

Mensagem:
“Seu e-mail foi validado com sucesso. Sua solicitação está aguardando aprovação pela Rede Mais Social.”

Informações adicionais:

Prazo estimado de análise.

O que acontecerá após a aprovação (ex: recomendações de ONGs).

Botão:
Voltar à Página Inicial

## 12. (Opcional, Diferencial) Tela 8 – Acompanhar Status da Solicitação

Campos:

E-mail ou CPF/CNPJ

Código de acompanhamento (opcional)

Possíveis status:

Aguardando validação de e-mail

Aguardando aprovação

Aprovado

Rejeitado (com motivo)

Bloqueado (não aceitou termo)

## 13. Fluxos Alternativos

CPF/CNPJ já cadastrado:
Exibir mensagem e não permitir prosseguir.

Dados inválidos:
Destacar campos em vermelho e impedir avanço.

Pessoa Jurídica sem certidões:
Impedir avanço.

Recusa do termo:
Encerrar processo e definir situação como “Bloqueado”.

Link de e-mail expirado:
Permitir reenvio do link de validação.

Erro no envio de e-mail:
Exibir mensagem e opção “Tentar novamente”.

## 14. Mensagens de Erro e Sucesso

“Preencha todos os campos obrigatórios.”

“CPF/CNPJ inválido.”

“Selecione ao menos uma habilidade.”

“Certidão obrigatória.”

“E-mail de validação enviado com sucesso.”

“Link expirado. Reenviar?”

## 15. Regras de Usabilidade (Conforme RNF)

Processo deve ser concluído em menos de 7 minutos.

Indicador de progresso entre as etapas.

Botões “Voltar” em todas as etapas.

Autosave das informações.

Interface responsiva.

---

# UC003 – Aprova Afiliação (Administrador Rede Mais Social)
## 1. Objetivo

Permitir que o administrador da Rede Mais Social visualize, analise e aprove ou reprove solicitações de afiliação feitas por voluntários (Pessoa Física) ou organizações (Pessoa Jurídica). Durante a aprovação, o administrador pode consultar os dados informados, validar documentos, registrar motivos de reprovação e definir recomendações de ONGs/campanhas para o voluntário aprovado.

## 2. Tela 1 – Login do Administrador

Campos:

E-mail

Senha

Ações do sistema:

Validar credenciais.

Verificar permissões de administrador.

Controles:
Entrar | Esqueci minha senha

Opcional:
Autenticação em duas etapas (2FA).

## 3. Tela 2 – Painel de Afiliações Pendentes

Elementos:

Lista de solicitações pendentes com colunas:

Nome / ONG

Tipo (PF ou PJ)

Data da solicitação

Situação (pendente, validado e-mail, etc.)

Ações (Ver Detalhes)

Filtros:

Tipo (PF/PJ)

Data

Situação

Habilidades/interesses (opcional)

Localização

Recursos:

Busca por nome, CPF ou CNPJ.

Paginação.

Ação do usuário:
Selecionar uma solicitação e clicar em “Ver Detalhes”.

Fluxo alternativo:
Se não houver pendências → exibir “Nenhuma solicitação pendente no momento”.

## 4. Tela 3 – Detalhes do Candidato

Para Pessoa Física:

Dados pessoais.

Perfil (disponibilidade, localização).

Habilidades (listas selecionadas).

Interesses.

Histórico de eventos (ex: data do envio, data da validação de e-mail).

Para Pessoa Jurídica:

Dados da ONG (Razão Social, CNPJ, área de atuação).

Representante legal.

Certidões enviadas (com opção de visualizar documento).

Anexos/documentos.

Ações do administrador:

Aprovar

Reprovar (obrigatório informar motivo)

Controles:
Voltar | Aprovar | Reprovar

## 5. Tela 4 – Recomendar ONG/Campanhas (apenas em caso de aprovação de voluntário PF)

Objetivo: Preparar recomendações automáticas para o voluntário based on habilidades, interesses e localização.

Elementos:

Lista de ONGs compatíveis (filtradas por perfil e região).

Campanhas disponíveis por ONG.

Pontuação ou relevância (opcional).

Campo de observações (administrador pode personalizar a recomendação).

Ações:

Selecionar ONGs/campanhas recomendadas.

Prosseguir com a aprovação.

Controles:
Voltar | Confirmar Recomendações

Observação:
Se não houver ONG compatível, permitir avançar sem recomendações e informar posteriormente.

## 6. Tela 5 – Confirmação de Aprovação

Ações automáticas do sistema:

Gerar credenciais de acesso para o voluntário (login/senha).

Enviar e-mail de boas-vindas.

Enviar lista de recomendações (se aplicável).

Alterar status da solicitação para “Aprovado”.

Registrar auditoria da ação (quem aprovou, data e hora).

Mensagem ao administrador:
“Afiliação aprovada com sucesso. Credenciais e orientações enviadas ao voluntário.”

Botão:
Voltar ao Painel

## 7. Fluxo de Reprovação

Quando o administrador seleciona “Reprovar”:

Campo obrigatório: Motivo da reprovação.

Botão Confirmar.

Ações do sistema:

Enviar e-mail ao solicitante com o motivo da reprovação.

Alterar status para “Rejeitado”.

Registrar auditoria.

Mensagem ao administrador:
“Solicitação reprovada e notificações enviadas.”

## 8. Fluxos Alternativos

| Situação                                | Ação / Resultado                                                                 |
|-----------------------------------------|-----------------------------------------------------------------------------------|
| Sem solicitações pendentes              | Exibir tela vazia com instruções                                                 |
| Falha na visualização de documentos     | Exibir erro e opção de tentar novamente                                          |
| Motivo de reprovação não informado      | Bloquear ação e exibir “Informe o motivo da reprovação”                          |
| Nenhuma ONG compatível                  | Permitir aprovação sem recomendação e registrar informação                        |
| Erro ao enviar e-mail                   | Exibir alerta e registrar log, permitir reenviar                                 |
| Admin sem permissão                     | Negar acesso e redirecionar para login                                           |

## 9. Mensagens de Erro e Sucesso

“Informe o motivo da reprovação.”

“Afiliação aprovada com sucesso.”

“Afiliação reprovada. Notificação enviada.”

“Nenhuma ONG compatível encontrada.”

“Erro ao enviar e-mail. Tente novamente.”

## 10. Regras de Usabilidade (RNF)

Aprovação deve ocorrer em menos de 15 minutos.

Dados organizados e fáceis de visualizar.

Botões de ação sempre visíveis (Aprovar / Reprovar).

Histórico/auditoria disponível.

Interface clara para análise de documentos (no caso de PJ).

Sistema responsivo.
# UC002 – Classes Candidatas (Solicita Afiliação – Voluntário)
## 1. Classes Principais

| Classe               | Responsabilidade                                                  | Atributos principais |
|----------------------|-------------------------------------------------------------------|----------------------|
| Voluntario           | Pessoa física que solicita afiliação                              | id, nomeCompleto, cpf, email, enderecoResidencial, enderecoComercial, dataNascimento, nacionalidade, profissao |
| Perfil               | Preferências e alcance do voluntário                              | id, voluntarioId, disponibilidade, localizacaoAtuacao, raioDeslocamento |
| Disponibilidade      | Dias/turnos disponíveis                                           | id, voluntarioId, diaSemana, periodo |
| Habilidade           | Catálogo de habilidades                                           | id, nome, descricao |
| VoluntarioHabilidade | Junção voluntário x habilidade + nível                            | id, voluntarioId, habilidadeId, nivel {iniciante, intermediario, avancado} |
| Interesse            | Catálogo de interesses/áreas                                      | id, nome |
| VoluntarioInteresse  | Junção voluntário x interesse                                     | id, voluntarioId, interesseId |
| TermoCompromisso     | Versão vigente do termo                                           | id, versao, dataPublicacao, descricaoGeral |
| AceiteTermo          | Aceite do termo pelo voluntário                                   | id, voluntarioId, termoId, dataAceite |
| ValidacaoEmail       | Controle de validação por e-mail                                  | id, solicitacaoId, email, token, dataEnvio, dataValidacao, expiracao |
| SolicitacaoAfiliacao | Processo de solicitação (PF)                                      | id, voluntarioId, dataEnvio, status {pendente, validandoEmail, aguardandoAprovacao, aprovado, rejeitado, bloqueado} |



## 2. Relações entre as classes (UC002)

- Voluntario 1–1 Perfil
- Voluntario 1–N Disponibilidade
- Voluntario N–N Habilidade (via VoluntarioHabilidade)
- Voluntario N–N Interesse (via VoluntarioInteresse)
- Voluntario 1–N SolicitacaoAfiliacao
- Voluntario 1–1 AceiteTermo (para a versão vigente do termo)
- SolicitacaoAfiliacao 1–1 ValidacaoEmail


# UC003 – Classes Candidatas (Aprovar Afiliação – Administrador)
## 1. Classes Principais

| Classe               | Responsabilidade                                                  | Atributos principais |
|----------------------|-------------------------------------------------------------------|----------------------|
| Administrador        | Usuário com permissão para aprovar/reprovar                       | id, nome, email, papel |
| ONG                  | Organização parceira                                              | id, razaoSocial, cnpj, endereco, areaAtuacao |
| RepresentanteLegal   | Responsável pela ONG                                              | id, ongId, nome, email, documentoIdentificacao, cargo |
| CertidaoDocumento    | Certidões da ONG                                                  | id, ongId, tipoCertidao {probidade, inelegibilidade}, urlArquivo, dataEmissao, dataValidade |
| Campanha             | Oportunidade vinculada à ONG                                      | id, ongId, nome, descricao, local, dataInicio, dataFim |
| SolicitacaoAfiliacao | Solicitação (PF ou PJ) a ser analisada pelo Administrador         | id, voluntarioId?, ongId?, dataEnvio, status {pendente, aguardandoAprovacao, aprovado, rejeitado, bloqueado} |
| Recomendacao         | Resultado do matching para o voluntário                           | id, voluntarioId, ongId, campanhaId?, dataGeracao, relevancia, observacao |
| CredencialAcesso     | Credencial criada após aprovação                                  | id, voluntarioId, login, senhaHash, dataCriacao |
| NotificacaoEmail     | Log de e-mails enviados                                           | id, referenciaId, tipo {validacao, aprovacao, rejeicao, boasVindas}, dataEnvio, statusEnvio |
| Auditoria            | Registro de ações administrativas                                 | id, adminId, acao, alvo, dataHora, detalhe |

## 2. Explicação das Classes (Contexto de Domínio)

AdministradorRMS: Usuário com permissão para aprovar ou reprovar solicitações.

SolicitacaoAfiliacao: Representa o processo de afiliação de PF ou PJ (status: pendente, validando e-mail, aguardando aprovação, aprovado, rejeitado).

CandidatoVoluntario: Versão detalhada da solicitação de Pessoa Física (dados do voluntário após validação de e-mail).

ONG / Campanha: Entidades do sistema utilizadas para vincular voluntários a oportunidades.

Recomendacao: Resultado do matching entre habilidades/interesses e campanhas/ONGs.

CredencialAcesso: Gerada após aprovação do voluntário (login/senha).

EmailNotificacao: Registro de e-mails enviados (boas-vindas, aprovação, reprovação, etc).

Auditoria: Registra todas ações importantes (quem aprovou, quem reprovou, quando, qual motivo).

## 3. Relações entre as Classes (UC003)
- Administrador 1–N SolicitacaoAfiliacao (analisa/aprova/reprova)
- Administrador 1–N Recomendacao (gera)
- ONG 1–1 RepresentanteLegal
- ONG 1–N CertidaoDocumento
- ONG 1–N Campanha
- Recomendacao N–1 Voluntario, 1–1 ONG, 0..1 Campanha
- Aprovacao de SolicitacaoAfiliacao → 1–1 CredencialAcesso para o Voluntario
- Eventos de status (validacao/aprovacao/rejeicao) → 1–N NotificacaoEmail
- Toda acao administrativa → 1–N Auditoria

## 4. Observações

SolicitacaoAfiliacao centraliza o processo (PF ou PJ).

CandidatoVoluntario só existe após validação de e-mail → coerente com fluxo.

Recomendacao respeita habilidades, interesses e localização do voluntário.

CredencialAcesso representa criação de conta (somente após aprovação).

Auditoria mostra rastreabilidade (quem aprovou, quando, por quê).

EmailNotificacao mantém histórico (importante para conformidade).

Uso de classes do domínio (ONG, Campanha, Termo, Status) e não classes técnicas genéricas.


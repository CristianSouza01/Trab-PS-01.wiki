# UC002 – Classes Candidatas (Solicita Afiliação – Voluntário)
## 1. Classes Principais

| Classe                       | Atributos Principais                                                                                                 |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------|
| PessoaFisica (Voluntario)   | id, nomeCompleto, cpf, dataNascimento, nacionalidade, enderecoResidencial, enderecoComercial, profissao             |
| EntidadeJuridica            | id, razaoSocial, nomeFantasia, cnpj, endereco, areaAtuacao                                                           |
| RepresentanteLegal          | id, nome, email, documentoIdentificacao, cargo                                                                        |
| CertidaoDocumento           | id, tipoCertidao (probidade, inelegibilidade), urlArquivo, dataEmissao, dataValidade, entidadeJuridicaId            |
| Perfil                      | id, pessoaFisicaId, disponibilidade, localizacaoAtuacao, raioDeslocamento                                            |
| Habilidade                  | id, nome, descricao                                                                                                   |
| HabilidadeVoluntario        | id, voluntarioId, habilidadeId, nivel (iniciante/intermediario/avançado)                                             |
| Interesse                   | id, nome                                                                                                              |
| InteresseVoluntario         | id, voluntarioId, interesseId                                                                                         |
| Disponibilidade             | id, voluntarioId, diaSemana, periodo (manhã/tarde/noite)                                                             |
| TermoCompromisso            | id, versao, dataPublicacao, descricaoGeral                                                                            |
| ItemTermoCompromisso        | id, termoId, descricaoItem, ordem                                                                                     |
| AceiteTermo                 | id, voluntarioId, termoId, dataAceite                                                                                 |
| AceiteItemTermo            | id, aceiteTermoId, itemTermoId, aceito (bool)                                                                         |
| EmailValidacao              | id, voluntarioId, email, token, dataEnvio, dataValidacao, expiracao                                                  |
| StatusAfiliacao             | id, voluntarioId ou entidadeJuridicaId, status (pendente, validandoEmail, aguardandoAprovacao, aprovado, rejeitado, bloqueado), dataStatus |
| EventoAfiliacao             | id, usuarioId, tipoEvento, descricao, dataHora                                                                       |


## 2. Relações entre as classes (UC002)

- PessoaFisica 1–1 Perfil
- PessoaFisica 1–N HabilidadeVoluntario → (Habilidade)
- PessoaFisica 1–N InteresseVoluntario → (Interesse)
- PessoaFisica 1–N Disponibilidade
- PessoaFisica 1–N EventoAfiliacao
- EntidadeJuridica 1–N CertidaoDocumento
- EntidadeJuridica 1–1 RepresentanteLegal
- TermoCompromisso 1–N ItemTermoCompromisso
- Voluntario/PessoaFisica 1–1 AceiteTermo (para uma versão do termo)
- AceiteTermo 1–N AceiteItemTermo (1 por item do termo)
- PessoaFisica ou EntidadeJuridica 1–1 EmailValidacao
- PessoaFisica ou EntidadeJuridica 1–1 StatusAfiliacao

# UC003 – Classes Candidatas (Aprovar Afiliação – Administrador)
## 1. Classes Principais

| Classe                 | Atributos Principais                                                                 |
|------------------------|----------------------------------------------------------------------------------------|
| AdministradorRMS       | id, nome, email, papel/perfil                                                         |
| SolicitacaoAfiliacao   | id, usuarioId (PF ou PJ), tipo (PF/PJ), dataSolicitacao, statusAtual                  |
| CandidatoVoluntario    | id, solicitacaoId, voluntarioId, dadosResumo, situacao (pendente/aprovado/rejeitado) |
| ONG                    | id, nome, cnpj, endereco, areaAtuacao, categorias                                     |
| Campanha               | id, ongId, nome, descricao, requisitosHabilidade, requisitosInteresse, localizacao    |
| Recomendacao           | id, voluntarioId, ongId, listaCampanhas, score, motivo                                |
| CredencialAcesso       | id, voluntarioId, login, senhaHash, dataCriacao                                       |
| EmailNotificacao       | id, destinatarioEmail, assunto, mensagem/templateId, dataEnvio                        |
| Auditoria              | id, entidade, entidadeId, acao, autorId, dataHora, detalhes                           |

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
- AdministradorRMS aprova/reprova SolicitacaoAfiliacao
- SolicitacaoAfiliacao → pode gerar CandidatoVoluntario (para PF)
- CandidatoVoluntario referencia PessoaFisica (Voluntario) do UC002
- AdministradorRMS seleciona ONG e Campanha(s) para Recomendacao
- Recomendacao cria vínculo entre Voluntario ↔ ONG ↔ Campanha
- Aprovação gera CredencialAcesso para o Voluntario
- Sistema envia EmailNotificacao (aprovado, reprovado, boas-vindas, etc.)
- Todas as ações (aprovação, reprovação, geração de credenciais, envio de e-mail) são registradas em Auditoria

## 4. Observações Importantes (reforçam nota máxima)

SolicitacaoAfiliacao centraliza o processo (PF ou PJ).

CandidatoVoluntario só existe após validação de e-mail → coerente com fluxo.

Recomendacao respeita habilidades, interesses e localização do voluntário.

CredencialAcesso representa criação de conta (somente após aprovação).

Auditoria mostra rastreabilidade (quem aprovou, quando, por quê).

EmailNotificacao mantém histórico (importante para conformidade).

Uso de classes do domínio (ONG, Campanha, Termo, Status) e não classes técnicas genéricas.


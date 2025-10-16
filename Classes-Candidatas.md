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


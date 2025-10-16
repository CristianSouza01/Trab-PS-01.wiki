#  Protótipo – Sequência de Telas

##  UC002 – Solicita Afiliação (Voluntário)

 Tela 1 – Iniciar Afiliação
 • Campos: E-mail*; CPF* (ou CNPJ*); botão “Prosseguir”.
 • Ação: verificar se já existe cadastro (e-mail/CPF/CNPJ).
 • Erros: já cadastrado → instrução para suporte; formatação inválida.

 Tela 2 – Identificação
 • Campos pessoa física: Nome*, Sexo, Data de Nascimento, Nacionalidade, Endereço residencial e
 comercial, Profissão.
 • Pessoa jurídica (CNPJ): upload de certidões negativas; dados do representante legal (Nome,
 E-mail, Documento).
 • Controles: Próximo / Voltar; autosave; máscara de campos.

 Tela 3 – Perfil, Habilidades e Interesses
 • Seletores de habilidades (chips + busca); nível de proficiência; interesses; disponibilidade
 (dias/horas); localização e raio.
 • Validação de obrigatórios; contagem de etapas.

 Tela 4 – Termo de Compromisso
• Exibição resumida + link para termo completo; checkbox “Li e concordo”.
 • Ações: Aceitar (prossegue) / Recusar (encerra e bloqueia).

 Tela 5 – Verifique seu e-mail
 • Mensagem: “Enviamos um link para validar seu e-mail (válido por 24h).”.
 • Botões: Reenviar após 60s; Alterar e-mail; Ajuda.

 Tela 6 – E-mail Validado
 • Mensagem de status: “Aguardando aprovação”.
 • O que acontece depois: SLA estimado, acompanhamento de status.

---

##  UC003 – Aprova Afiliação (Administrador Rede Mais Social)

 Tela 1 – Login Admin
 • Campos: E-mail, Senha; lembrar-me; 2FA opcional.
 • Perfis e permissões por papel.

 Tela 2 – Painel de Afiliações Pendentes
 • Lista com filtros (data, status, PF/PJ, local, habilidades); busca; paginação.
 • Colunas: Nome/ONG, Tipo (PF/PJ), Data solicitação, Situação, Ações.

 Tela 3 – Detalhe do Candidato
 • Resumo de identificação, perfil/habilidades/interesses, anexos (PJ), log de eventos.
 • Ações: Aprovar / Reprovar; campo obrigatório de motivo na reprovação.

 Tela 4 – Recomendações (ONG/Campanhas)
 • Lista de ONG/campanhas compatíveis (matching por habilidades/interesses/local).
 • Controles: aprovar recomendações; editar pesos; observações ao voluntário.

 Tela 5 – Conclusão
 • Geração de login/senha; disparo de e-mails: credenciais, boas-vindas e recomendações.
 • Retorno ao painel com mensagem de sucesso; auditoria registrada

---

### (Opcional, mas recomendado) Tela 0 – Página Inicial
- CTAs: “Quero ser Voluntário” | “Sou ONG”
- Links: Termos de Uso, Política de Privacidade (LGPD)

---

## Fluxos Alternativos – UC002 (Solicita Afiliação)
- **Duplicidade**: e-mail/CPF/CNPJ já cadastrados → mostrar mensagem e orientar contato com suporte; não prosseguir.
- **Dados inválidos**: destacar campos em vermelho e impedir avanço (em TELA 2/3/4).
- **Pessoa Jurídica (CNPJ)**: exigir upload de certidões e dados do representante legal.
- **Recusa do termo**: registrar não-aceite e encerrar (estado “Bloqueado”).
- **Token expirado**: permitir reenvio do e-mail de validação e orientar novo clique.
- **Acessibilidade/UX**: autosave por etapa; indicador de progresso (ex.: “Etapa 3 de 6”).

## Fluxos Alternativos – UC003 (Aprova Afiliação)
- **Sem pendências**: exibir estado vazio com instruções e filtros.
- **Reprovação**: motivo obrigatório; registrar auditoria; enviar e-mail de reprovação ao voluntário.
- **Sem ONG compatível**: concluir aprovação e informar que recomendações chegarão depois.
- **Erros de sistema**: mensagens claras e ação de retry; manter filtros e seleção do admin.

---

## Navegação & Mensagens (Ambos os UCs)
- **Progresso**: “Passo X de Y” no topo do formulário.
- **Controles**: Voltar | Próximo/Concluir sempre visíveis.
- **Mensagens**: sucesso/erro por etapa; textos curtos e específicos (microcopy).
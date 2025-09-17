# Casos de Uso

## UC002 – Solicita Afiliação (Voluntário)
- **Ator principal:** Voluntário
- **Objetivo:** Solicitar afiliação à plataforma
- **Pré-condição:** Formulário de afiliação exibido
- **Pós-condição:** Estado do candidato armazenado como "Aguardando Aprovação"

### Fluxo Principal
1. Voluntário informa e-mail e CPF/CNPJ
2. Sistema busca cadastro existente
3. Exibe formulários (identificação, perfil, interesses)
4. Validação de dados
5. Aceite do termo de compromisso
6. Envio de e-mail de validação
7. Situação atualizada para "Aguardando Aprovação"

---

## UC003 – Aprova Afiliação (Administrador R+S)
- **Ator principal:** Representante Rede Mais Social
- **Objetivo:** Aprovar ou rejeitar afiliação
- **Pré-condição:** Sessão de administrador válida
- **Pós-condição:** Status atualizado, recomendações armazenadas, credenciais enviadas

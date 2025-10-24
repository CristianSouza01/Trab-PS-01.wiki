# Diagramas de Projeto – Rede Mais Social

Esta seção apresenta os **Diagramas de Projeto** elaborados a partir dos casos de uso **UC002 (Solicita Afiliação)** e **UC003 (Aprova Afiliação)**.  
Os diagramas foram **desenhados manualmente**, representando de forma clara as interações e estruturas de classes que compõem o sistema **Rede Mais Social**.  

Cada caso de uso possui:
- Um **Diagrama de Sequência**, mostrando o fluxo de mensagens e interações entre os atores e os componentes do sistema.  
- Um **Diagrama de Classes de Projeto**, evidenciando a estrutura técnica das classes responsáveis por implementar o cenário.

---

## 🧩 UC002 – Solicita Afiliação (Voluntário)

Este caso de uso descreve o processo em que um voluntário (pessoa física ou jurídica) realiza a solicitação de afiliação à Rede Mais Social, preenchendo seus dados e aceitando o termo de compromisso.  

### 🔄 Diagrama de Sequência  
Representa o fluxo de ações entre o **Voluntário**, a **Interface de Afiliação** e os serviços responsáveis pelo registro, validação de e-mail e aceite de termo.

![Diagrama de Sequência UC002 – Cristian Souza](URL_IMAGEM_SEQUENCIA_UC002)

###  Diagrama de Classes de Projeto  
Apresenta as classes de software que implementam as funcionalidades do processo de solicitação de afiliação, organizadas em camadas (Interface, Serviço, Repositório e Domínio).

![Diagrama de Classes UC002 – Cristian Souza](URL_IMAGEM_CLASSES_UC002)

**Autor:** *Cristian Souza*  
**Responsável pelo Caso de Uso UC002 – Solicita Afiliação*

---

###  UC003 – Aprovar Afiliação (Administrador)

Este caso de uso representa o processo de análise e aprovação de uma solicitação de afiliação, realizado pelo administrador do sistema. Envolve a verificação das informações, geração de credenciais e envio de notificações.

###  Diagrama de Sequência  
Mostra o fluxo de interações entre o **Administrador**, a **Interface de Administração** e os serviços responsáveis por aprovação, credenciais e notificações.

![Diagrama de Sequência UC003 – Artur Campi](URL_IMAGEM_SEQUENCIA_UC003)

###  Diagrama de Classes de Projeto  
Apresenta as classes técnicas envolvidas na análise e aprovação da solicitação, incluindo controladores, serviços e repositórios utilizados pelo administrador.

![Diagrama de Classes UC003 – Artur Campi](URL_IMAGEM_CLASSES_UC003)

**Autor:** *Artur Campi*  
**Responsável pelo Caso de Uso UC003 – Aprovar Afiliação*

---

###  Considerações Finais

Os diagramas de projeto apresentados acima complementam o **modelo de domínio** e os **protótipos de interface**, demonstrando como o sistema será implementado tecnicamente, de forma modular e organizada.

Esses modelos permitem compreender a **lógica de interação** e a **estrutura de classes** que dão suporte aos fluxos principais do sistema **Rede Mais Social**.

---

**Disciplina:** Projeto de Software  
**Professora:** *(adicione o nome da professora, se desejar)*  
**Autores:** Cristian Souza e Artur Campi  
**Projeto:** Rede Mais Social  

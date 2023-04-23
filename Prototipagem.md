# Planejamento do Protótipo

**Data de Início:** 20/03/2023

**Data de Término:** 24/03/2023


## Introdução
<p align = "justify"> O protótipo tem como objetivo mostrar a visualização da aplicação de modo básico, permitindo entender como serão feitos as telas, quais funcionalidades irão ter e também como é feito a integração. Para acessar o link de nosso figma basta clicar em [nosso prótipo](https://www.figma.com/proto/xnWcOGWqTWh0rima2UJpIZ/SACCE?node-id=6-5&scaling=scale-down&page-id=0%3A1&starting-point-node-id=6%3A5).</p>

## Papéis

* **Desenvolvimento:** Toda a equipe esteve envolvida

* **Validação:** Marlos Ribeiro, nosso cliente do STI e orientador; e também Vinícius, um dos gestores da SEGEL

## Histórias Alocadas para a prototipagem
## Overview
| História | Alocado? |
| -------- | :----: |
| Criação de diferentes personas | :white_check_mark: |
| Login com UFPE ID ou Gov.br | :x: |
| Visualização dos espaços disponíveis ou não (filtragem) | :white_check_mark: :x: |
| Visualização dos horários disponíveis | :white_check_mark: |
| Reserva de espaços | :white_check_mark: |
| Visualização das solicitações pelo admin | :white_check_mark: |
| Visualização dos tipos de usuário | :white_check_mark: |
| Visualização das informações de cada usuário pelo admin | :white_check_mark: |

### Criação de diferentes personas
* **Contexto:** Garantir que os usuários tenham um acesso rápido a reserva, mas não vejam todas as solicitações ou informações de espaço, usuário, etc. E o admin será aquele que poderá ter acesso a todas as telas, logo, temos essa diferenciação entre usuários para garantir permissões diferentes.

### Login com UFPE ID ou Gov.br
* **Contexto:** Permitir que os usuários internos e professores da UFPE acessem com o UFPE ID (@ufpe.br) para agilizar no login. E os usuários externos usariam o gov.br. Porém, esse é um detalhe que deve ser abordado com cuidado para não prejudicar o login, então optamos por fazer um básico no primeiro momento.

<div align="center" >
  <a href="https://www.figma.com/file/xnWcOGWqTWh0rima2UJpIZ/SACCE?node-id=0-1&t=vOQWn1kl1Am3C2VB-0"><img src="https://user-images.githubusercontent.com/52607671/233807209-412a75c2-87bd-42bb-9a18-d503bb225ae9.png" width=600 height=400></img></a>
</div>

### Visualização dos espaços disponíveis ou não (filtragem)
* **Contexto:** Garantir que os todos os espaços sejam listados e oferecer a filtragem para mostrar aqueles disponíveis e aqueles em manutenção. O botão de filtragem aparece no protótipo, mas era só para demonstrar a ideia, logo, não está realmente filtrando, essa parte ficando para o desenvolvimento futuro.

<div align="center" >
  <a href="https://www.figma.com/file/xnWcOGWqTWh0rima2UJpIZ/SACCE?node-id=0-1&t=vOQWn1kl1Am3C2VB-0"><img src="https://user-images.githubusercontent.com/52607671/233807360-2d448362-cc80-4f06-942b-8e852ca4e0de.png" width=600 height=400></img></a>
</div>

### Visualização dos horários disponíveis
* **Contexto:** Ao clicar em um espaço desejamos mostrar um calendário representando todos os horários já reservados para guiar o usuário e também fornecer transparência nas informações. Caso não seja possível, vamos optar por um envio de mensagem de erro na reserva.

<div align="center" >
  <a href="https://www.figma.com/file/xnWcOGWqTWh0rima2UJpIZ/SACCE?node-id=0-1&t=vOQWn1kl1Am3C2VB-0"><img src="https://user-images.githubusercontent.com/52607671/233807388-5c2791e4-e6bb-405d-848a-c3a7f4566047.png" width=600 height=400></img></a>
</div>

### Reserva de espaços
* **Contexto:** Ao clicar em "reservar" o usuário irá preencher as mesmas informações que normalmente faria antes, porém, agora usando um sistema mais rápido e intuitivo, bem como salvando os dados no banco de dados da SEGEL para uma análise eficiente.

<div align="center" >
  <a href="https://www.figma.com/file/xnWcOGWqTWh0rima2UJpIZ/SACCE?node-id=0-1&t=vOQWn1kl1Am3C2VB-0"><img src="https://user-images.githubusercontent.com/52607671/233807538-80734a1b-4146-461c-82b7-70a00ad63b3b.png" width=600 height=400></img></a>
</div>

### Visualização das solicitações pelo admin
* **Contexto:** O admin possui uma aba a mais no seu menu bar capaz de mostrar e notificar quando uma solicitação é feita e então aprová-la ou rejeitá-la. Há também a verificação e listagem de todas as solicitações por categoria, permitindo uma análise mais precisa e também uma visibilidade melhor no estado de cada requisição.

<div align="center" >
  <a href="https://www.figma.com/file/xnWcOGWqTWh0rima2UJpIZ/SACCE?node-id=0-1&t=vOQWn1kl1Am3C2VB-0"><img src="https://user-images.githubusercontent.com/52607671/233807558-c3b1789a-3c25-4f0b-918e-e9cb3cada8a3.png" width=600 height=400></img></a>
  <a href="https://www.figma.com/file/xnWcOGWqTWh0rima2UJpIZ/SACCE?node-id=0-1&t=vOQWn1kl1Am3C2VB-0"><img src="https://user-images.githubusercontent.com/52607671/233807573-fa50b011-74be-460a-bdd6-bcf5341df17f.png" width=600 height=400></img></a>
</div>

### Visualização dos tipos de usuário
* **Contexto:** Os usuários podem verificar quais são todos os usuários cadastrados no sistema para verificar quantidade ou o tipo de usuário. Assim, é fácil ver quem são os gestores da SEGEL, quem são os professores e quem são os alunos.

<div align="center" >
  <a href="https://www.figma.com/file/xnWcOGWqTWh0rima2UJpIZ/SACCE?node-id=0-1&t=vOQWn1kl1Am3C2VB-0"><img src="https://user-images.githubusercontent.com/52607671/233807595-59f44089-4b1f-4dcf-a314-4773ed412e2b.png" width=600 height=400></img></a>
</div>

### Visualização das informações de cada usuário pelo admin
* **Contexto:** Os administradoes também podem visualizar informações sensíveis de cada usuário, tais como quantidade de reservas, nome, telefone, etc.

<div align="center" >
  <a href="https://www.figma.com/file/xnWcOGWqTWh0rima2UJpIZ/SACCE?node-id=0-1&t=vOQWn1kl1Am3C2VB-0"><img src="https://user-images.githubusercontent.com/52607671/233807604-dc3353e3-8c01-4314-8140-4903af3d8c3b.png" width=600 height=400></img></a>
</div>


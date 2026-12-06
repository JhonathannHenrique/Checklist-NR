# Checklist de Vistoria NR Detailer

App web de página única para a vistoria de entrada de veículos na NR Detailer (estética automotiva): o atendente preenche o checklist no celular, fotografa as avarias e envia ao cliente um laudo em PDF para aprovação.

**Acesse:** https://checklist-nr.vercel.app

## Sobre o projeto

Antes de começar o serviço, a estética precisa registrar o estado em que o carro chegou. Este checklist substitui a vistoria no papel: em poucos toques o atendente marca cada item, tira as fotos das avarias e gera um relatório com a identidade da empresa, que já sai pronto para compartilhar com o cliente pelo WhatsApp, junto de uma mensagem pedindo o "ESTOU DE ACORDO" para iniciar o serviço.

Tudo roda no navegador, sem back-end e sem instalação.

## Funcionalidades

- **Dados do atendimento:** nome do cliente, modelo/marca, placa e quilometragem.
- **Checklist por categoria:** Exterior (pintura e funilaria; pneus e rodas; vidros e retrovisores), Iluminação (faróis e lanternas) e Interior (bancos e higienização; painel e multimídia).
- **Status OK ou AVARIA** em cada item. Ao marcar avaria, abre um campo de observação e a câmera traseira do celular, com até 3 fotos por item, miniaturas e opção de excluir.
- **Logo da empresa:** usa o `logo.jpeg` do projeto e permite trocar por outro; o logo escolhido fica salvo no navegador (`localStorage`) e é recortado para o cabeçalho do PDF.
- **Laudo em PDF** (jsPDF + AutoTable): cabeçalho com logo, data e hora de emissão, bloco com cliente, veículo, placa e km, tabela de itens com status (avarias em vermelho) e observações, e as fotos das avarias.
- **Compartilhamento:** pela Web Share API, o PDF e a mensagem vão direto para o WhatsApp ou outro app. Se o navegador não suportar, o PDF é baixado e a mensagem é copiada para a área de transferência.
- Proteção contra clique duplo enquanto o PDF é gerado.

## Tecnologias

- HTML, CSS e JavaScript puros (um único `index.html`)
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 e [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) 3.5.25, via CDN
- APIs do navegador: Web Share, FileReader, Canvas, Clipboard e localStorage
- Publicado na Vercel

## Como rodar localmente

```bash
git clone https://github.com/JhonathannHenrique/Checklist-NR.git
cd Checklist-NR
npx serve .
```

Abra o endereço indicado no terminal. Para testar a câmera e o compartilhamento de arquivo, use o celular com o site em HTTPS (como na versão publicada).

## Projeto relacionado

- [NR-Detail](https://github.com/JhonathannHenrique/NR-Detail): landing page da NR Detailer com agendamento online ([nrdetailer.com.br](https://nrdetailer.com.br)).

## Autor

**Jhonathan Henrique** · [jhonathanhenrique.com.br](https://jhonathanhenrique.com.br) · [LinkedIn](https://www.linkedin.com/in/jhonathannhenrique/)

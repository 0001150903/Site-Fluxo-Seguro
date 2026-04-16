# 🛡️ Site Fluxo Seguro

O **Site Fluxo Seguro** é uma solução de cibersegurança projetada para viabilizar o uso de óculos inteligentes (Smart Glasses) em ambientes industriais críticos, como plataformas e refinarias. O sistema atua como um mediador seguro entre o hardware vestível e os modelos de IA corporativos, garantindo que nenhum dado sensível seja exposto indevidamente.

Este projeto foi desenvolvido como resposta ao desafio de garantir o acesso seguro à IA corporativa via dispositivos AR/VR.

## 🚀 Principais Funcionalidades

- **📍 Geofencing Dinâmico:** Monitoramento em tempo real via GPS/Wi-Fi que desativa hardware sensível (câmera e microfone) ao entrar em zonas de segredo industrial.
- **🔐 Autenticação Contínua:** Verificação constante de presença e biometria de retina. Se o dispositivo for removido do rosto, a sessão é encerrada instantaneamente.
- **⚖️ Governança de IA com ABAC:** Controle de acesso baseado em atributos (quem, onde, quando). A IA só fornece dados se o contexto operacional for validado.
- **🛡️ Filtro Zero Trust:** Aplicação do princípio de "nunca confiar, sempre verificar" para cada requisição de dado.
- **📜 Certificado Digital Único:** Cada dispositivo possui um certificado (mTLS) que impede o uso de hardwares não autorizados na rede.

## 🛠️ Tecnologias Utilizadas

- **Frontend do Protótipo:** HTML5, CSS3 (Modern Tech UI), JavaScript (Simulação de estados).
- **Conceito de Segurança:** Protocolos Zero Trust, mTLS, ABAC e Geofencing.

## 📂 Estrutura do Projeto

- `/index.html`: Protótipo funcional contendo o Dashboard do Administrador e o HUD (Heads-Up Display) do Smart Glass.
- `/docs`: Documentação técnica e Lean Canvas.
- `/assets`: Imagens e diagramas da arquitetura.

## 💻 Como Rodar o Protótipo

1. Clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/fluxo-seguro-ai-gateway.git](https://github.com/seu-usuario/fluxo-seguro-ai-gateway.git)

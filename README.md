# ⌨️ Linux Keylogger (Educational Tool) 🛡️

Este é um projeto de **Cibersegurança** desenvolvido para entender como as teclas são capturadas a nível de kernel no Linux. Foi otimizado para funcionar em ambientes **Wayland** (como o Hyprland no Arch Linux).

## ✨ Funcionalidades
* **📡 Captura Low-Level:** Acede diretamente aos dispositivos de entrada via `/dev/input`.
* **🧹 Data Cleaning:** Processa a tecla `Backspace` em tempo real para manter o log limpo.
* **🌍 Suporte Internacional:** Compatível com layouts de teclado PT-PT e deteta corretamente `Caps Lock` e `Shift`.
* **🚀 Stealth Logic:** Utiliza caminhos relativos para maior portabilidade.

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Python 3.13+
* **Biblioteca Principal:** `keyboard`
* **Ambiente:** Arch Linux (Hyprland)

## 🚀 Como Utilizar
> **Nota:** Devido ao acesso ao hardware de input, este script requer privilégios de `sudo`.

## 🧪 Fluxo de Funcionamento
O script utiliza um **buffer** em memória para processar os eventos antes da escrita. Isto permite a normalização dos dados (como o tratamento de apagar caracteres).

1. **Interceção**: Captura scancodes brutos via `/dev/input/`.
2. **Processamento**: Traduz scancodes para caracteres de acordo com o layout do utilizador.
3. **Limpeza**: Executa a operação de `pop()` no buffer quando deteta a tecla `Backspace`.
4. **Persistência**: Grava o conteúdo limpo no ficheiro `log.txt`.

## 🧠 Aprendizagens Técnicas
* **Escalonamento de Privilégios**: Entendimento de por que certas ferramentas requerem `sudo` para interagir com o kernel.
* **Segurança no Wayland**: Implementação de soluções que contornam as restrições de isolamento de janelas do protocolo Wayland.
* **Gestão de Ficheiros em Python**: Manipulação de permissões (`chmod`) e caminhos relativos para portabilidade entre sistemas.

## ⚠️ Aviso Legal (Disclaimer)
> **Este projeto foi criado exclusivamente para fins educacionais e de pesquisa ética.** O uso desta ferramenta para monitorizar dispositivos sem autorização expressa é estritamente **proibido por lei**.
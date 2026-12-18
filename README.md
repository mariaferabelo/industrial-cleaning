# Apontamento de Horas · Industrial Cleaning

Sistema web **local e offline** para apontamento de horas trabalhadas, cálculo de horas extras e geração de relatórios da equipe da Industrial Cleaning.

Todo o sistema é um único arquivo HTML: não precisa de servidor, instalação nem internet. Os dados ficam em um arquivo de banco de dados próprio (`.icdb`), **criptografado**, salvo no computador do usuário.

---

## ✨ Funcionalidades

- **Lançar dia**: lançamento da equipe inteira em uma única tela.
  - *Turno padrão* preenche entrada e saída automaticamente.
  - *HE em lote* lança a mesma hora extra para vários funcionários de uma vez.
- **Cálculo automático das faixas de hora extra**
  - Dia útil: 2 h a 50%, 2 h a 70% e o restante a 80%.
  - Sábado, domingo e feriado: 100%.
- **Folha de ponto**: o mês de cada funcionário, pronta para impressão e assinatura.
- **Relatórios**: Relatório HH, Apuração de HE (com valores) e lançamentos detalhados. Todos podem ser impressos e exportados para Excel (`.xlsx`).
- **Painel**: gestão à vista com gráficos, incluindo um **Modo TV** em tela cheia que se atualiza sozinho.
- **Cadastros**: funcionários, setores, períodos de apuração (dia 20 ao dia 19), valores por hora e feriados (inclusive municipais).
- **Fechamento de período**: períodos fechados ficam protegidos contra alterações; é possível reabrir para correções.
- **Usuários e auditoria**: login com senha; cada alteração registra quem a fez.
- **Segurança**
  - Banco de dados criptografado com AES-GCM (chave derivada da senha via PBKDF2).
  - Chave de recuperação gerada na criação do banco.
  - Bloqueio automático após 30 minutos sem uso.
  - Detecção de edição simultânea: se o arquivo for alterado em outro lugar, o sistema para de salvar para não perder dados.
- **Backup**
  - Salvamento automático no arquivo `.icdb` a cada alteração.
  - Backup automático diário em uma pasta escolhida (mantém os últimos 30 dias).
  - Backup manual a qualquer momento.
- **Banco pronto para começar**: um banco novo já nasce com os setores, os períodos de apuração e os feriados nacionais.

---

## 🚀 Como usar

### Requisitos

- **Microsoft Edge** ou **Google Chrome** (desktop).
  O sistema usa a *File System Access API* para ler e gravar o arquivo `.icdb`, por isso **não funciona no Firefox nem no Safari**.

### Primeiro uso

1. Copie o arquivo `Apontamento de Horas.html` para uma pasta no computador.
2. Abra o arquivo com o Edge ou o Chrome (botão direito > *Abrir com*).
3. Clique em **Criar banco de dados (primeiro uso)**.
4. Cadastre os dois acessos de administrador (nome, usuário e senha com no mínimo 8 caracteres).
5. Clique em **Escolher local e criar** e salve o arquivo `.icdb`.
6. **Anote a chave de recuperação** exibida na tela e guarde em local seguro. Ela é a única forma de recuperar os dados se todos esquecerem a senha.
7. (Recomendado) Em **Usuários e backup**, clique em **Escolher pasta de backup**.
8. Cadastre os funcionários e os valores por hora em **Cadastros**.

### Uso diário

1. Abra `Apontamento de Horas.html`, escolha o usuário e digite a senha.
2. Se o navegador perguntar se pode **editar o arquivo**, clique em **Permitir**.
3. As alterações são salvas automaticamente; o aviso "Salvo às HH:MM" no topo confirma.

### Restaurar um backup

Clique no seu nome > **Sair** > **Abrir outro arquivo** e selecione o backup `.icdb`. A senha é a mesma da época em que o backup foi feito.

Mais detalhes no guia [`LEIA-ME.txt`](LEIA-ME.txt).

---

## 📁 Estrutura de arquivos

```
.
├── Apontamento de Horas.html   # O sistema completo (HTML + CSS + JavaScript, com bibliotecas embutidas)
├── LEIA-ME.txt                 # Guia de uso para o usuário final
├── .gitignore                  # Impede o envio do banco (*.icdb) e de planilhas
└── README.md                   # Este arquivo
```

O arquivo de dados (`*.icdb`) é criado pelo próprio sistema no primeiro uso e **não deve ser versionado**.

---

## 🛠️ Tecnologias

- **HTML5, CSS3 e JavaScript** puro, em um único arquivo autocontido
- **[File System Access API](https://developer.mozilla.org/docs/Web/API/File_System_API)**: leitura e gravação do banco `.icdb` direto no disco
- **Web Crypto API**: criptografia AES-GCM com derivação de chave PBKDF2
- **IndexedDB / localStorage**: preferências e referência ao último arquivo aberto
- **[Chart.js](https://www.chartjs.org/) 4.4.1**: gráficos do painel
- **[SheetJS (xlsx)](https://sheetjs.com/) 0.18.5**: exportação de relatórios para Excel

---

## ⚠️ Cuidados

- Use o sistema em **um computador por vez** com o mesmo arquivo `.icdb`.
- Não renomeie nem apague o arquivo `.icdb`. Se mudar de pasta, use **Abrir outro arquivo** na tela de entrada.
- Limpar os dados de navegação não apaga os dados (eles ficam no `.icdb`).

---

## 📄 Licença

Projeto de uso interno da Industrial Cleaning.

# 🍖 ChefNotes — Catálogo de Receitas (Pratos & Sobremesas)

Aplicativo móvel Android nativo desenvolvido em **Java** com persistência local em **SQLite** para o **Projeto Final da disciplina Linguagem de Programação Mobile** (Faculdade de Tecnologia Senac DF — Prof. Kristian Pacheco).

---

## 📋 Sobre o Projeto

O **ChefNotes** é um catálogo pessoal de receitas culinárias e preparos de churrasco projetado para funcionar de forma rápida e **100% offline**. O usuário pode registrar seus pratos favoritos, capturar fotos reais diretamente pela câmera do celular, consultar ingredientes e modos de preparo em uma interface moderna e gerenciar todo o acervo por meio de operações CRUD completas.

### 👥 Integrantes da Dupla
* **Lucas Josias Rocha Costa** — Desenvolvimento Android (Java), Arquitetura SQLite/DAO, Integração com Câmera e UI/UX.
* **Lucas da Silva Pereira** — Desenvolvimento Android (Java), Arquitetura SQLite/DAO, Integração com Câmera e UI/UX.

---

## 🎯 Funcionalidades Principais (CRUD Completo)

* **Listagem Dinâmica (`Read`):** Exibição das receitas salvas em cartões estilizados (`MaterialCardView` + `RecyclerView`), mostrando foto, título, categoria e tempo de preparo.
* **Cadastro de Receitas (`Create`):** Formulário intuitivo para adicionar título, categoria, tempo de preparo, ingredientes, modo de preparo e foto do prato.
* **Visualização Detalhada (`Read`):** Tela dedicada para leitura confortável da receita completa e visualização ampliada da imagem.
* **Edição de Receitas (`Update`):** Atualização de qualquer informação ou substituição da fotografia de receitas já cadastradas.
* **Exclusão Segura (`Delete`):** Remoção de receitas do banco de dados local com atualização imediata da listagem.
* **Integração com Câmera:** Captura de fotos diretamente pelo aplicativo com suporte a permissões em tempo de execução e fallback automático para logotipo padrão.

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

| Tecnologia / Biblioteca | Finalidade no Projeto |
| :--- | :--- |
| **Java (JDK 11 / 17)** | Linguagem principal de desenvolvimento orientada a objetos. |
| **Android SDK (API 24+ / Target 34+)** | Plataforma nativa e ciclo de vida de Activities e Intents. |
| **SQLite (`SQLiteOpenHelper`)** | Banco de dados relacional embarcado para persistência local offline. |
| **Material Design Components (`MaterialCardView`)** | Estilização moderna dos cartões de receitas, botões e paleta temática em vermelho/laranja. |
| **Glide (`com.github.bumptech.glide`)** | Carregamento assíncrono, cache e redimensionamento eficiente de imagens da câmera e drawables sem estourar memória (`OutOfMemoryError`). |
| **RecyclerView / ListView Customizado** | Renderização performática da lista de receitas na tela inicial. |
| **FileProvider / Camera Intent** | Comunicação segura com o aplicativo de câmera do sistema Android (compatível com Android 11+). |

---

## 🏗️ Arquitetura e Estrutura de Pastas

O projeto segue a separação de responsabilidades inspirada no padrão **MVC / DAO**:

```text
app/src/main/
├── java/br/com/senac/chefnotes/
│   ├── model/
│   │   └── Receita.java                  # Classe de domínio (Serializable)
│   ├── database/
│   │   ├── DatabaseHelper.java           # Criação e versionamento do banco SQLite
│   │   └── ReceitaDAO.java               # Operações CRUD (Insert, Select, Update, Delete)
│   ├── adapter/
│   │   └── ReceitaAdapter.java           # Adaptador da lista de cartões + Glide
│   └── view/
│       ├── MainActivity.java             # Tela inicial com listagem e botão de adicionar
│       ├── MainActivityTela2.java        # Cadastro e edição de receitas
│       ├── MainActivityTela3.java        # Captura de foto via Câmera Intent
│       └── MainDetalheReceitaActivity.java # Visualização detalhada, edição e exclusão
├── res/
│   ├── drawable/                         # Ícones, fundos e imagem padrão (carnelogo.jpeg)
│   ├── layout/                           # Arquivos XML das telas e itens de lista
│   └── values/                           # Paleta de cores (vermelho/laranja), strings e temas
└── AndroidManifest.xml                   # Declaração de Activities, Permissões e <queries>
```

---

## 📄 Documentação de Regras de Negócio

Conforme exigido nos critérios de avaliação da disciplina, todas as **Regras de Negócio (RN01 a RN08)**, **Requisitos Funcionais (RF01 a RF07)** e o **Dicionário de Dados SQLite** estão documentados separadamente no arquivo:
* `Regras_de_Negocio_ChefNotes.docx`

---

## 🚀 Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone https://github.com/JosiasDev98/ChefNotes.git
   ```
2. Abra o projeto no **Android Studio** (versão Hedgehog ou superior).
3. Aguarde a sincronização do **Gradle** para baixar as dependências (`Material Components` e `Glide`).
4. Conecte um dispositivo físico Android (com Depuração USB ativada) ou inicie um emulador AVD (API 30+ recomendada).
5. Clique em **Run (`Shift + F10`)** para compilar e instalar o aplicativo.

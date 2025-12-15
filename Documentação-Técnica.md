# Requisitos funcionais
- Registrar e apresentar informações do projeto em uma interface web.

- Divulgar conteúdo educativo sobre educação ambiental para a comunidade e escolas.

- Permitir acesso público a materiais educativos (textos, imagens, vídeos).

- Gerenciar usuários (ex.: administradores que postam novos conteúdos).

- Exibir eventos, notícias e atualizações relacionadas às atividades ambientais.

# Diagrama de caso de uso

![Diagrama de caso de uso](https://github.com/ProjetoIntegrador-2Semestre/Guardi-sDas-guas/blob/docs/docs/diagramas/casoDeUso.jpg)

# Tecnologias usadas 💻

## FrontEnd
![image](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white) ![image](https://img.shields.io/badge/next%20js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![image](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

### Protótipo
O protótipo do conceito do projeto foi feito pelo Felipe Cutiur usando a ferramenta figma:

![protótipo figma](https://github.com/ProjetoIntegrador-2Semestre/Guardi-sDas-guas/blob/docs/docs/imagens/Projeto%20Integrador%202%20%E2%80%93%20Figma.png)

## BackEnd
![image](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![image](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=Swagger&logoColor=white) ![image](https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white&style=for-the-badge) ![image](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white) ![image](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)

### Diagrama de classes
Diagrama de Classes que será usado para criar as tabelas do banco de dados PostgreSQL.
    
---
```mermaid
classDiagram
    class Usuario {
        +Integer Id
        +String Nome
        +String Email
        +String Senha
        +String Bio
        +String FotoPerfil
        +login()
        +registrar()
        +recuperarSenha()
        +editarPerfil()
    }

    class Postagem {
        +Integer Id
        +String Titulo
        +String Conteudo
        +Date DataCriacao
        +String ImagemCapa
        +Integer Likes
        +criar()
        +editar()
        +excluir()
        +compartilhar()
    }

    class Comentario {
        +Integer Id
        +String Texto
        +Date Data
        +publicar()
    }

    class Evento {
        +Integer Id
        +String Titulo
        +Date DataHora
        +String Local
        +String Descricao
        +inscrever()
    }

    class Galeria {
        +Integer Id
        +String TituloAlbum
        +adicionarFoto()
    }

    class Midia {
        +Integer Id
        +String Url
        +String Tipo
    }

    %% Relacionamentos
    Usuario "1" --> "*" Postagem : cria/autor
    Usuario "1" --> "*" Comentario : escreve
    Usuario "1" --> "*" Evento : participa
    
    Postagem "1" --> "*" Comentario : possui
    Postagem "1" --> "*" Midia : contem
    
    Galeria "1" --> "*" Midia : armazena
    
    Evento "*" --> "1" Usuario : organizado_por
```

# Documetos
- [Artigo do Projeto](https://github.com/ProjetoIntegrador-2Semestre/Guardi-sDas-guas/blob/docs/docs/artigo/artigoCientifico.docx)
- [Relatorios da semana de projetos](https://github.com/ProjetoIntegrador-2Semestre/Guardi-sDas-guas/blob/docs/docs/Relatorios/relatorioSemanal.docx)
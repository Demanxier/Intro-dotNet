# Introdução ao .NET — MVC, REST API, Entity Framework e Testes

![C#](https://img.shields.io/badge/C%23-.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Entity Framework](https://img.shields.io/badge/ORM-Entity%20Framework-512BD4?style=flat-square)
![xUnit](https://img.shields.io/badge/Tests-xUnit-512BD4?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

Projeto de estudo em **C# / .NET** reunindo três camadas na mesma solução para gerenciar `Categorias` e `Produtos`:

- **`IntroMVC/`**: aplicação web ASP.NET MVC com Razor Views, Entity Framework Core e migrations.
- **`Intro API/`**: API REST expondo endpoints de categorias e produtos sobre o mesmo contexto EF.
- **`IntroTestes/`**: testes unitários do controller de categorias (`CategoriaControllerTest.cs`).

## Como rodar (com SDK .NET instalado)

```bash
git clone https://github.com/Demanxier/Intro-dotNet.git
cd Intro-dotNet

# Rodar a API
dotnet run --project "Intro API/IntroAPI.csproj"

# Ou rodar os testes unitários
dotnet test IntroTestes/IntroTeste.csproj
```

## Licença

MIT — veja [LICENSE](LICENSE).

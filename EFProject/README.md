# EFProject – Entity Framework com C# e MySQL

Projeto baseado no tutorial e atividades práticas da disciplina Tópicos Especiais (Prof. Escobar).

## Estrutura de Pastas

```
EFProject/
├── Models/
│   ├── Estudante.cs        (Tutorial)
│   ├── Produto.cs          (Atividade 1)
│   ├── Cliente.cs          (Atividade 2)
│   ├── Curso.cs            (Atividades 3 e 5)
│   ├── ItemEstoque.cs      (Atividade 4)
│   ├── Professor.cs        (Atividade 5)
│   ├── Pedido.cs           (Atividade 6)
│   └── ItemPedido.cs       (Atividade 6)
├── Data/
│   └── AppDbContext.cs
├── Repositories/
│   ├── EstudanteRepository.cs   (Tutorial)
│   ├── ProdutoRepository.cs     (Atividade 1)
│   ├── ClienteRepository.cs     (Atividade 2)
│   ├── CursoRepository.cs       (Atividade 3)
│   ├── ItemEstoqueRepository.cs (Atividade 4)
│   ├── ProfessorRepository.cs   (Atividade 5)
│   └── PedidoRepository.cs      (Atividade 6)
├── Program.cs
├── EFProject.csproj
└── README.md
```

## Pré-requisitos

- .NET 8 SDK
- MySQL rodando localmente
- Banco de dados `escola` criado no MySQL

## Configuração do Banco

No MySQL, execute:
```sql
CREATE DATABASE escola;
```

A string de conexão está em `Data/AppDbContext.cs`. Ajuste usuário e senha se necessário:
```
server=localhost;database=escola;user=root;password=123
```

## Como Rodar

### 1. Instalar pacotes
```bash
dotnet restore
```

### 2. Criar e aplicar as migrations
```bash
dotnet ef migrations add Inicial
dotnet ef database update
```

> Se o comando `dotnet ef` não for encontrado, instale com:
> ```bash
> dotnet tool install --global dotnet-ef
> ```

### 3. Executar
```bash
dotnet run
```

## Atividades implementadas

| Atividade | Descrição | Desafio |
|-----------|-----------|---------|
| Tutorial  | CRUD de Estudante | - |
| 1 | CRUD de Produto | Listar acima de preço mínimo |
| 2 | CRUD de Cliente | Validação de e-mail + busca por e-mail |
| 3 | Lista de Cursos | Filtrar por carga horária + ordenar por nome |
| 4 | Controle de Estoque | Baixa de estoque + impede negativo |
| 5 | Professor e Cursos (1:N) | Include + relacionamento |
| 6 | Pedido e Itens (1:N) | Include + total de itens |

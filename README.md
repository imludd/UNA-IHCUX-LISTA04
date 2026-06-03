# 🛡️ Missão 04 - Operação Escudo Digital

## 📖 Sobre a Atividade

Esta atividade teve como objetivo aplicar conceitos de Interação Humano-Computador (IHC) por meio da implementação da **5ª Heurística de Nielsen: Prevenção de Erros**.

Foi desenvolvido um sistema de cadastro simples em C# utilizando .NET, capaz de lidar com erros de entrada do usuário de forma amigável, evitando que a aplicação seja encerrada abruptamente.

O projeto demonstra a importância do tratamento de exceções para aumentar a robustez do software e melhorar a experiência do usuário.

---

## 🎯 Objetivos

* Compreender o conceito de prevenção de erros.
* Utilizar estruturas de tratamento de exceções em C#.
* Implementar os blocos `try`, `catch` e `finally`.
* Evitar falhas inesperadas causadas por entradas inválidas.
* Melhorar a comunicação entre sistema e usuário através de mensagens amigáveis.

---

## 🛠️ Tecnologias Utilizadas

* C#
* .NET SDK
* Visual Studio Code
* Terminal (CMD / PowerShell)

---

## 📂 Estrutura do Projeto

```text
una-ihcux-lista04/
│
├── SistemaRobusto/
│   ├── Program.cs
│   ├── SistemaRobusto.csproj
│   └── obj/
│
├── evidencia-sucesso.png
├── evidencia-erro.png
└── README.md
```

---

## 🚀 Funcionalidades

O sistema solicita ao usuário sua idade e tenta converter a informação digitada para um número inteiro.

### Cenário de Sucesso

Quando o usuário informa um número válido:

```text
Digite sua idade para continuar: 25

✅ Acesso liberado! Idade 25 registrada com sucesso.
```

### Cenário de Erro

Quando o usuário informa letras ou caracteres inválidos:

```text
Digite sua idade para continuar: vinte

[ERRO DE UX]: Você digitou letras em um campo que só aceita números!
DICA: Tente novamente inserindo apenas algarismos (ex: 25).
```

---

## 💡 Conceito de UX Aplicado

### 5ª Heurística de Nielsen

**Prevenção de Erros**

Um bom sistema deve ser projetado para evitar que erros aconteçam ou minimizar seus impactos quando ocorrerem.

Ao invés de permitir que o programa apresente uma mensagem técnica incompreensível ou seja encerrado inesperadamente, o sistema identifica o problema e fornece orientações claras para o usuário corrigir a entrada.

Isso reduz a frustração e melhora a usabilidade da aplicação.

---

## 🔧 Tratamento de Exceções

### Bloco Try

Contém o código que pode gerar erros durante a execução.

```csharp
int idade = int.Parse(entrada);
```

### Bloco Catch

Captura a exceção e exibe uma mensagem amigável ao usuário.

```csharp
catch (FormatException)
{
    Console.WriteLine("Você digitou letras em um campo numérico.");
}
```

### Bloco Finally

Executado independentemente de ocorrer erro ou não.

```csharp
finally
{
    Console.WriteLine("O sistema encerrou a tentativa de operação.");
}
```

---

## 🧠 O que é o Try-Catch?

O mecanismo `try-catch` é utilizado para capturar e tratar erros que podem ocorrer durante a execução de um programa.

Sem ele, uma entrada inválida poderia encerrar a aplicação imediatamente, exibindo informações técnicas difíceis de compreender.

Com o tratamento de exceções, o software permanece estável e fornece feedback compreensível ao usuário.

---

## ⭐ Dica de Desenvolvimento

Além do `try-catch`, o C# oferece o método `int.TryParse()`.

Exemplo:

```csharp
if (int.TryParse(entrada, out int idade))
{
    Console.WriteLine("Idade válida!");
}
else
{
    Console.WriteLine("Digite apenas números.");
}
```

Essa abordagem evita a geração de exceções e é bastante utilizada em aplicações profissionais.

---

## ▶️ Como Executar

1. Abra o terminal.
2. Navegue até a pasta do projeto.

```bash
cd SistemaRobusto
```

3. Execute a aplicação.

```bash
dotnet run
```

4. Teste informando:

* Um número válido (ex.: 25)
* Um texto inválido (ex.: vinte)

---

## 📸 Evidências

### Caminho Feliz

Adicionar a captura de tela do sistema registrando uma idade válida.

```markdown
![Execução com Sucesso](./evidencia-sucesso.png)
```

### Caminho do Erro

Adicionar a captura de tela mostrando a mensagem de erro amigável.

```markdown
![Execução com Erro Tratado](./evidencia-erro.png)
```

---

## 🧠 Reflexão sobre UX

### Pergunta

**Quando o programa "crasha" e fecha sozinho por um erro de digitação, qual é o sentimento do usuário? Como o tratamento de erros (mensagens amigáveis) ajuda na confiança que o usuário tem no software?**

### Resposta

Quando um programa fecha inesperadamente após um simples erro de digitação, o usuário geralmente sente frustração, insegurança e perda de confiança no sistema. Muitas vezes ele acredita que fez algo errado ou que o software possui defeitos.

O tratamento adequado de erros melhora significativamente a experiência do usuário porque explica claramente o que aconteceu e como corrigir o problema. Mensagens amigáveis tornam o sistema mais acolhedor, reduzem a ansiedade e transmitem a sensação de que o software é confiável, estável e preparado para lidar com situações inesperadas.

---

## 📚 Aprendizados

Durante esta atividade foi possível aprender:

* Conceitos de robustez de software.
* Tratamento de exceções em C#.
* Uso dos blocos `try`, `catch` e `finally`.
* Aplicação da Heurística de Prevenção de Erros.
* Importância do feedback amigável na Experiência do Usuário (UX).

---

## 👩‍💻 Autora

**Ludmilla Santos**

Estudante de Ciência da Computação

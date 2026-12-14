# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega

### Configure

<img width="729" height="626" alt="image" src="https://github.com/user-attachments/assets/63b51ba8-3111-47b9-b6dd-a8519224502c" />


**Pergunta:** "Oi! Quem é você e como pode me ajudar nos meus estudos na DIO?"

**Resposta (resumo):** O DIO Agent se apresentou como mentor de tecnologia focado em ajudar estudantes a aprender com autonomia (sem entregar respostas prontas para copiar). Listou as frentes de apoio: montar plano de estudos, destravar desafios com dicas passo a passo, explicar conceitos de forma simples, pesquisar novidades atualizadas, revisar portfólio/GitHub e orientar na Carreira AI Builder. Terminou perguntando em que momento dos estudos na DIO eu estou hoje.

---

### Estudar

<img width="720" height="553" alt="image" src="https://github.com/user-attachments/assets/c3d172ef-0456-4fbf-be56-6a19eee0bb58" />


**Pergunta:** "Me explica o que é uma skill e um harness no contexto de um agente de IA. Meu nível: uso IA no dia a dia e crio softwares e planejamentos, mas nunca configurei um agente."

**Resposta (resumo):**
- **Harness** é o ambiente de execução que envolve o modelo de IA (gerencia conversa, lê arquivos, oferece ferramentas e controla permissões e o ciclo de execução).
- **Skill** é um guia/procedimento reutilizável em texto (geralmente Markdown) que ensina *como* executar uma tarefa específica dentro do harness.
- **Analogia:** modelo = cérebro; harness = chassi/runtime; skill = playbook ou SOP.
- **Exemplo concreto:** no próprio DIO Agent, o harness (ex.: Antigravity, Claude Code, Cursor) lê o `AGENTS.md` e carrega a skill `skills/explain-concept/SKILL.md` quando o estudante pede uma explicação.
- **Enganos comuns:** achar que a skill funciona sozinha sem harness, confundir skill com prompt pontual ou achar que trocar o agente exige sempre trocar o modelo.

---

### Praticar

> _Cole o print da dica que destravou você._

**Contexto:** Desafio de Código em JavaScript para somar todos os números de 1 até `N`. O código imprimia apenas o último número:

```javascript
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
```

**Dica recebida (sem resposta pronta):** O agente confirmou que a estrutura (`gets()`, inicialização de `soma`, laço `for` e `print(soma)`) estava certa e aplicou duas dicas graduais:
- **Conceito:** diferença entre *substituir* o valor de uma variável e *acumular* valores nela.
- **Direção:** focar apenas na linha dentro do `for` e fazer um teste mental com `n = 3` para observar o que acontece com o valor que já estava guardado em `soma` a cada volta.

---

### Planejar

<img width="723" height="525" alt="image" src="https://github.com/user-attachments/assets/b2d0c728-1dba-4631-94be-ba3b24ca8005" />


**Objetivo informado:**
- **Trilha:** AI Builder
- **Prazo:** 8 semanas
- **Nível:** Intermediário
- **Tempo disponível:** 1 hora por dia, de segunda a sexta (5 h/semana = 40 h totais)
- **Momento atual:** reta final da Formação de base **Inteligência Artificial na Prática** (falta o último curso ou pouco a mais).

**Encaminhamento na conversa:**
- O agente apresentou a estrutura da Carreira AI Builder (a base *Inteligência Artificial na Prática* + as três Formações: *Inteligência Artificial Aplicada a Negócios*, *Desenvolvimento de SaaS com IA e Claude Code* e *Formação Avançada em Orquestração de Agentes de IA*).
- Pelo perfil (intermediário e cria softwares), recomendou **Desenvolvimento de SaaS com IA e Claude Code** como próximo passo.
- Também pesquisou o histórico de volta às aulas EAD do Centro Paula Souza (2024: início de fevereiro; 2025: 10/02; 2026: 09/02) e as datas do Carnaval de 2027 (8 a 10/02), confirmando a janela de ~8 a 9 semanas antes do retorno após o Carnaval para executar o plano.
- **Próximo passo pendente:** escolher a Formação específica da Carreira AI Builder para gerar o cronograma semana a semana com os módulos reais.

---

### Como foi para você

Excelente, gostei bastante da primeira impressão que tive e pretendo testar algumas coisas referentes a planejamento de carreira com ele.

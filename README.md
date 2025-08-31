# PDF Boleto Reader com IA (Vue + API Prompt)

## Descrição

Este é um projeto de estudo feito em **Vue**, que demonstra como usar **API Prompt** para processar e extrair informações de um **PDF de boleto bancário**.

O usuário faz upload de um documento PDF, e a aplicação utiliza o modelo **Gemini Nano** integrado ao Chrome para:

* Ler e detalhar as informações do boleto.
* Avaliar e indicar a **confiabilidade dos dados extraídos**.

> Este projeto tem foco em aprendizado e exploração de novas tecnologias, não sendo indicado para uso em produção.

---

## Tecnologias

* [Vue 3](https://vuejs.org/)
* [Vite](https://vitejs.dev/) (build tool)
* [API Prompt (Prompt, Summarizer, Writer, Rewriter)](https://developer.chrome.com/docs/ai/prompt-api)

---

## Requisitos de uso

As APIs de IA do Chrome possuem requisitos específicos e **não funcionam em dispositivos móveis**.

### Requisitos mínimos

* **Sistema operacional**:

  * Windows 10 ou 11
  * macOS 13 (Ventura) ou superior
  * Linux
  * ChromeOS 16389.0.0+ em dispositivos \[Chromebook Plus]

* **Armazenamento**: pelo menos 22 GB livres no volume do perfil do Chrome

* **GPU**: 4 GB ou mais de VRAM

* **Rede**: conexão estável e ilimitada

> Observação: se o espaço livre cair para menos de 10 GB, o modelo será removido do dispositivo e baixado novamente quando os requisitos forem atendidos.

---

##  Como rodar localmente

```bash
# Clone este repositório
git clone 

# Entre na pasta
cd pdf-boleto-reader

# Instale as dependências
npm install

# Rode o projeto
npm run dev
```

---

## Limitações

* Só funciona no navegador **Google Chrome** (versão compatível).
* Não disponível para **dispositivos móveis**.

---

## Sessões
Depois que a API Prompt puder ser executada, crie uma sessão com a função `create()`.

* Também da pra usa um campo `signal`, que permite transmitir um `AbortSignal` para destruir a sessão.
```javascript
const controller = new AbortController();
stopButton.onclick = () => controller.abort();

const session = await LanguageModel.create({
  signal: controller.signal,
});
```

* Anexar mensagens
É útil enviar comandos predeterminados com antecedência para preencher a sessão, assim o modelo pode começar a processar.
```javascript
const session = await LanguageModel.create({
  initialPrompts: [
    {
      role: 'system',
      content:
        'Você é um analista habilidoso que consegue extrair dados de arquivos pdf no formato boleto.',
    },
  ],
  expectedInputs: [{ type: 'pdf' }],
});
```

## Tokens
Cada sessão tem um número máximo de tokens que pode processar. Confira seu progresso em relação a esse limite com o seguinte:
```javascript
  console.log(`${session.inputUsage}/${session.inputQuota}`);
```

## Comandar o modelo

* `prompt()`
Se você espera um resultado curto, que retorna a resposta assim que ela estiver disponível.
```javascript
  const session = await LanguageModel.create();

  const result = await session.prompt('Me conte uma piada!');
  console.log(result);
```

* `promptStreaming()`
Se você espera uma resposta mais longa, que permite mostrar resultados parciais à medida que chegam do modelo. Ela retorna um `ReadableStream`.
```javascript
  const session = await LanguageModel.create();

  const stream = session.promptStreaming('Me conte uma piada de uma historia engraçada e complexa!');
  for await (const chunk of stream) {
    console.log(chunk);
  }
```

* Parar de pedir
As funções prompt() e promptStreaming() aceitam um segundo parâmetro opcional com um campo signal, que permite interromper a execução de solicitações.

# Encerrar uma sessão
Chame `destroy()` para liberar recursos se você não precisar mais de uma sessão.

> Observação: É recomendável manter a sessão se você pretende solicitar o modelo com frequência, já que a criação de uma sessão pode levar algum tempo.

## Referências

* [API Prompt (Prompt, Summarizer, Writer, Rewriter)](https://developer.chrome.com/docs/ai/prompt-api)
* [Vue.js](https://vuejs.org/)

---
# Faça Conexões Automaticas no Linkedin !
Bot feito com javascript para fazer conexões automaticas no linkedin


# LinkedIn Auto Connect

Script simples em JavaScript para clicar automaticamente em todos os botões **"Conectar"** visíveis na página do LinkedIn.

## Funcionalidades

* Localiza todos os botões com o texto **Conectar**
* Realiza os cliques automaticamente
* Adiciona intervalos entre ações para evitar cliques instantâneos
* Funciona com carregamento dinâmico de perfis

## Como usar

1. Acesse uma página do LinkedIn contendo sugestões de conexão.
2. Abra o DevTools do navegador (`F12`).
3. Vá para a aba **Console**.
4. Cole o código abaixo.
5. Pressione **Enter**.

## Código

```javascript
function sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

async function conectarTodos() {
    while (true) {
        const botoes = [...document.querySelectorAll("button")]
            .filter(btn =>
                btn.innerText.trim() === "Conectar" &&
                !btn.dataset.processado
            );

        if (botoes.length === 0) {
            console.log("Nenhum botão restante.");
            break;
        }

        for (const botao of botoes) {
            botao.dataset.processado = "true";

            botao.scrollIntoView({ block: "center" });

            await sleep(1000);

            botao.click();

            await sleep(2000);
        }
    }
}

conectarTodos();
```

## Observações

* O LinkedIn pode alterar sua estrutura HTML a qualquer momento, o que pode exigir ajustes no script.
* Utilize com responsabilidade.
* Este projeto tem finalidade educacional e de automação de tarefas repetitivas.

## Licença

MIT License

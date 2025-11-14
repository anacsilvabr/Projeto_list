README

Este documento implica sobre a atividade de "Introdução ao React", que o mesmo pede adicionar um botão de remover a uma lista de tarefas.

```
import { useState } from "react";
const [tarefas, setTarefas] = useState([]);
const [input, setInput] = useState("");

function adicionarTarefa() {
  if (input.trim() !== "") {
    setTarefas([...tarefas, input]); 
    setInput(""); // limpa o campo
  }
}

```

Depois disso fiz um botão de remover tarefas, a ação que falta na lista.

```
function removerTarefa(index) {
  const novasTarefas = tarefas.filter((_, i) => i !== index);
  setTarefas(novasTarefas); 
}

```

coloquei como essas funções são usadas no JSX

```

<div className="input-area">
  <input
    type="text"
    placeholder="Digite uma tarefa..."
    value={input}
    onChange={(e) => setInput(e.target.value)}
  />
  <button onClick={adicionarTarefa}>Adicionar</button>
</div>

<ul className="lista">
  {tarefas.map((tarefa, index) => (
    <li key={index} className="item">
      <span>{tarefa}</span>
      <button className="btn-remover" onClick={() => removerTarefa(index)}>
        Remover
      </button>
    </li>
  ))}
</ul>

```

Por final personalizei o css com um estilo bem "barbie", sendo sincera que tive ajuda para fazer o css.

Explicação de JSX: O JSX é uma extensão da sintaxe da linguagem JS, que é possível programar junto com uma linguagem quase indenticar do HTML.

Explicação sobre os componentes: componentes são como uma função dentro da aplicação, são elementos reutilizavéis (que nem função) que são diretamente ligados a interface do usuário UI.

Explicação sobre a diferença do JSX e HTML:
  O JSX é uma EXTENSÃO da sintaxe que js, usada em arquivos JSs, e HTML é uma linguagem de marcação que é usada pra estruturar um código, mesmo sendo parecidas no contexto real e ambas são diferentes e dependendo da aplicação uma é melhor que a outra.

Caso queira vê a fundo todas alterações estão dentro da src, a pasta das funcionalidade é o App.jsx e o css é o Index.css.

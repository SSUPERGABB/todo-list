# To-Do List in React

Conversione in React (Vite) della [To-Do List in Vanilla JavaScript](../../tree/main): stesso problema, stessa chiave `localStorage` (`todo-tasks`), stesso formato dei dati.

## Funzioni

- aggiungere un task (pulsante o Invio)
- completare / riaprire un task con un click sul titolo
- eliminare un task con il pulsante ×
- contatore di totali e completati
- persistenza dei dati con `localStorage`

## Avvio

```bash
npm install
npm run dev
```

Poi apri l'indirizzo mostrato nel terminale (di solito `http://localhost:5173`).

## Struttura

```
index.html
src/
  main.jsx
  App.jsx                 # stato (tasks), azioni, localStorage, contatore
  index.css               # stesso CSS della versione Vanilla
  components/
    TodoInput.jsx         # form controllato: raccoglie il testo e lo passa ad App
    TodoList.jsx          # riceve l'array e lo trasforma in righe (con key)
    TodoItem.jsx          # un singolo task: completa al click, elimina con ×
```

Lo stato vive in `App`: i dati scendono ai figli come props, gli eventi risalgono come funzioni (`onAggiungi`, `onToggle`, `onElimina`).

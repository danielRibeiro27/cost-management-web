# Copilot Instructions - Cost Management Web

## Visão Geral da Arquitetura

Aplicação React 18 para gerenciamento de custos de projetos. Usa **json-server** como backend mock (porta 5000) e **React Router v6** para navegação SPA.

### Fluxo de Dados
```
db.json (mock DB) ↔ json-server:5000 ↔ fetch API ↔ React Components (useState/useEffect)
```

O modelo de dados principal é **Project** que contém **Services** embutidos:
```javascript
// Estrutura em db.json
{ name, budget, category: {id, name}, cost, services: [{id, name, cost, description}] }
```

## Comandos de Desenvolvimento

```bash
npm start           # Frontend em localhost:3000
npm run backend     # json-server em localhost:5000 (NECESSÁRIO para dados)
npm test            # Jest + React Testing Library
```

**Importante:** Execute `npm run backend` em terminal separado antes de testar funcionalidades.

## Estrutura de Componentes

```
src/components/
├── form/       # Componentes reutilizáveis: Input, Select, SubmitButton
├── layout/     # Container, Navbar, Footer, Message, Loading, LinkButton
├── pages/      # Rotas: Home, Projects, ProjectEdit, NewProject, Company, Contact
├── project/    # ProjectCard, ProjectForm
└── services/   # ServiceCard, ServiceForm
```

## Padrões do Projeto

### CSS Modules
Cada componente usa seu próprio `.module.css`. Aplicar classes com `styles.nomeDaClasse`:
```javascript
import styles from './Component.module.css';
<div className={styles.container}>
```

Classes dinâmicas/condicionais via template literals:
```javascript
className={`${styles.message} ${styles[type]}`}
```

### Componentes de Formulário
Componentes de form (`Input`, `Select`, `SubmitButton`) recebem props padronizadas:
```javascript
<Input 
  type="text" 
  text="Label" 
  name="fieldName"           // Usado como id e para handleChange
  placeholder="..." 
  handleOnChange={handleChange} 
  value={state.fieldName} 
/>
```

O padrão `handleChange` usa `[e.target.name]` para atualização dinâmica:
```javascript
function handleChange(e) {
  setProject({...project, [e.target.name]: e.target.value});
}
```

### Comunicação com Backend
Todas as requisições usam `fetch` com padrão consistente:
```javascript
fetch('http://localhost:5000/endpoint', {
  method: 'GET|POST|PATCH|DELETE',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(data)  // quando necessário
})
.then(resp => resp.json())
.then(data => { /* atualizar state */ })
.catch(err => console.log(err))
```

### Navegação e Mensagens
Usa `useNavigate` para redirecionamento com state:
```javascript
navigate("/projects", {state: {message: "Success!"}});
```

Receber mensagem na página destino:
```javascript
const location = useLocation();
if(location.state) { message = location.state.message; }
```

### Loading States
Padrão de loading com timeout simulado e estado booleano:
```javascript
const [removeLoading, setRemoveLoading] = useState(false);
// setTimeout no useEffect, depois: setRemoveLoading(true)
{!removeLoading && <Loading/>}
```

## Validações de Negócio

- **Budget vs Cost:** Ao editar projeto, budget não pode ser menor que cost total
- **Serviços:** Custo do serviço não pode exceder budget restante do projeto
- **Custo calculado:** `project.cost` é soma dos custos de todos os services

## Convenções de Código

- Arquivos `.js` para componentes (não TypeScript)
- Um componente por arquivo, export default no final
- Props desestruturadas na assinatura da função: `function Component({prop1, prop2})`
- Ícones via `react-icons/bs` (Bootstrap icons)
- UUIDs para IDs de services via `uuid` package

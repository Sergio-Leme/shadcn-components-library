# 📦 Shadcn Components Library - CSW

Biblioteca curada de templates shadcn/ui para projetos empresariais da CSW.

## 🎯 Templates Disponíveis

### 1. **Shadcn Admin** ⭐ Recomendado
- **Repo:** [Sergio-Leme/shadcn-admin](https://github.com/Sergio-Leme/shadcn-admin)
- **Original:** satnaing/shadcn-admin (10.3k ⭐)
- **Demo:** [shadcn-admin.netlify.app](https://shadcn-admin.netlify.app/)
- **Stack:** Vite + React + TypeScript + shadcn/ui
- **Features:**
  - ✅ 10+ páginas prontas (Dashboard, Tables, Profile, Settings...)
  - ✅ Dark/Light mode automático
  - ✅ Sidebar responsiva com menu colapsável
  - ✅ Command palette (busca global - Cmd+K)
  - ✅ RTL support
  - ✅ Acessibilidade WCAG

### 2. **Shadcn UI Kit Free**
- **Repo:** [Sergio-Leme/shadcn-admin-dashboard-free](https://github.com/Sergio-Leme/shadcn-admin-dashboard-free)
- **Original:** bundui/shadcn-admin-dashboard-free (242 ⭐)
- **Site:** [shadcnuikit.com](https://shadcnuikit.com)
- **Stack:** Next.js + TypeScript + Framer Motion
- **Features:**
  - ✅ 1 Dashboard completo
  - ✅ 5+ páginas customizáveis
  - ✅ Animações com Framer Motion
  - ✅ Premium components

### 3. **Next Dashboard Starter**
- **Repo:** [Sergio-Leme/next-shadcn-dashboard-starter](https://github.com/Sergio-Leme/next-shadcn-dashboard-starter)
- **Original:** Kiranism/next-shadcn-dashboard-starter (5.6k ⭐)
- **Demo:** [dub.sh/shadcn-dashboard](https://dub.sh/shadcn-dashboard)
- **Stack:** Next.js 16 + App Router + shadcn/ui
- **Features:**
  - ✅ Next.js 16 (última versão)
  - ✅ Feature-based organization
  - ✅ Auth layouts prontos
  - ✅ Estrutura modular escalável

## 🛠️ Como Usar no AIFind

### Opção 1: Clonar componentes específicos
```bash
# Clone o template desejado
git clone https://github.com/Sergio-Leme/shadcn-admin

# Copie componentes para o AIFind
cp -r shadcn-admin/src/components/* aifind-agent-hub/src/components/
```

### Opção 2: Git Submodule (recomendado)
```bash
cd aifind-agent-hub
git submodule add https://github.com/Sergio-Leme/shadcn-admin templates/shadcn-admin
```

## 🎨 Aplicar Tema do Tweakcn

1. Acesse o AIFind no Lovable
2. Abra o chat do Lovable
3. Cole o CSS do tema (disponível em [tweakcn.com](https://tweakcn.com))
4. Os componentes assumirão automaticamente o novo tema

## 📊 Componentes Disponíveis

### Páginas
- **Dashboard:** Analytics, Sales, Overview, Reports
- **Auth:** Login, Register, Forgot Password
- **User:** Profile, Settings, Account
- **Admin:** Users Management, Roles, Permissions

### Componentes
- **Data Tables:** Sortable, filterable, pagination, export
- **Charts:** Bar, Line, Area, Pie, Donut (Recharts)
- **Forms:** Validation, multi-step, file upload, rich text
- **Modals:** Confirm, alerts, custom, drawer
- **Navigation:** Sidebar, breadcrumbs, tabs, pagination
- **Cards:** Stats, metrics, content, interactive
- **Notifications:** Toast, alerts, banners

## 🔄 Manter Atualizado

```bash
# Atualizar com mudanças do upstream
cd Sergio-Leme/shadcn-admin
git remote add upstream https://github.com/satnaing/shadcn-admin
git fetch upstream
git merge upstream/main
```

## 📝 Uso em Outros Projetos CSW

| Projeto | Status | Descrição |
|---------|--------|-----------|  
| **AIFind** | 🟢 Ativo | Agent management platform |
| **TrackCargo** | 🟢 Ativo | Logistics tracking |
| **MySend/Veridoc AI** | 🟡 Em desenvolvimento | Document signing |
| **Pipedeal** | 🟡 Em desenvolvimento | Internal CRM |
| **Board Governance** | 🔵 Planejado | Corporate governance |

## 📚 Recursos Adicionais

- **shadcn/ui Docs:** [ui.shadcn.com](https://ui.shadcn.com)
- **Tailwind CSS:** [tailwindcss.com](https://tailwindcss.com)
- **Recharts:** [recharts.org](https://recharts.org)
- **Radix UI:** [radix-ui.com](https://radix-ui.com)

---

**Criado em:** 29/11/2025  
**Última atualização:** 29/11/2025  
**Mantido por:** CSW Technology Team  
**Licença:** MIT (conforme templates originais)

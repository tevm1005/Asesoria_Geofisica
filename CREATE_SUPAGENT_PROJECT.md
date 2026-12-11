# Creating a New Project with dsh-superagent

Based on your existing superagent profile setup, here's how to create a new project.

## Current Configuration

Your superagent profile is already set up with:
- **Source:** GitHub (enabled)
- **Agent Account:** `lalove1005` (configured in CLI)
- **Policy:** Allows `lalo1005` to request work
- **Executor Directory:** `/home/lalo1005/.dsh/state/superagent/work`

## Option 1: New GitHub Repository Project (Recommended)

### Step 1: Create a New GitHub Repository

```bash
# Create a new repository for your project
# Replace "my-new-project" with your desired repo name
gh repo create my-new-project --public --description "My new superagent project"
cd my-new-project
git push -u origin main
```

### Step 2: Configure Superagent Source

1. Open the DSH Web UI at `http://127.0.0.1:3080`
2. Go to **Settings → Superagent**
3. Click **Sources** → **GitHub**
4. Enable the source and add your new repository to the "Monitored Repositories" list

### Step 3: Set Up Allowed Users (Policy)

In the same Superagent settings:
1. Go to **Policy**
2. Add your GitHub username (`lalo1005`) or other team members who should be able to request work

### Step 4: Configure Execution Environment

In Superagent settings:
1. Go to **Execution**
2. Set a new workspace directory for this project:
   - **Checkout directory:** `/home/lalo1005/.dsh/state/superagent/work/my-new-project`
3. The prepare script will automatically handle checkouts per Ticket

## Option 2: Use Existing Workspace as a Project

Your existing `Asesoria_Geofisica` workspace can also be configured:

### Step 1: Add as New GitHub Repository

If you want to track this workspace with superagent:

```bash
cd /home/lalo1005/Documents/deepseek-harness/default-workspace/Asesoria_Geofisica
git init  # If not already a git repo
git remote add origin https://github.com/lalo1005/asesoria-geofisica.git
git push -u origin main
```

### Step 2: Configure in Superagent Panel

1. In DSH Web UI **Settings → Superagent**
2. **Sources → GitHub → Repository**
3. Add: `lalo1005/asesoria-geofisica` (or your actual repo name)

## How to Request Work (Once Configured)

Once your project is set up, you can request work by:

### GitHub Method (Recommended)

1. Create an Issue in your repository
2. Comment on the issue:
   ```
   @lalove1005 Please help me with [your request]
   ```
   
   Or use the superagent's special comment syntax if configured.

### Direct Message Method

If you've configured the superagent for your account, you can also:
1. Open a conversation with the superagent
2. Describe the work you need

## Understanding the Workflow

```
You → GitHub Issue → Superagent Source → Thread → Eval → Assignment → Executor → Result → You
```

1. **Trigger:** Your comment/mention on an issue
2. **Eval:** The agent evaluates if it should accept
3. **Assignment:** Work is assigned to an Executor
4. **Execution:** Work runs in isolated tmux sessions
5. **Result:** Pull request, comment, or file changes posted back

## Superagent Panel

Access the superagent panel at:
- **URL:** `http://127.0.0.1:3080/panel` (or similar)
- Look for the **Superagent** entry in the sidebar

This shows:
- Active work items
- Running sessions
- Completed tickets
- Issues that need attention

## Key Files Reference

| File | Purpose |
|------|---------|
| `docs/001-domain.md` | Core concepts: Source, Thread, Ticket, Assignment |
| `docs/002-authorization.md` | Policy and permissions |
| `docs/003-execution.md` | How work is executed |
| `docs/006-deployment.md` | Full setup guide |
| `docs/008-cookbook.md` | Extending with new Sources |

## Quick Commands

```bash
# Check superagent status
dsh plugin superagent status

# Restart superagent profile
dsh --profile superagent start

# Check running sessions
tmux list-sessions | grep superagent

# View logs
cat ~/.dsh/state/superagent/logs/*.log
```

## Next Steps

1. **Restart DSH** to ensure the plugin is loaded
2. **Open the Web UI** at `http://127.0.0.1:3080`
3. **Navigate to Settings → Superagent** to configure your new project
4. **Test with a simple request** on a test issue
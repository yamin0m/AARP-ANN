# Application System - Quick Command Reference

## 📋 Core Commands

| Command | Description |
|---------|-------------|
| `/applications create name:<name>` | Create a new application |
| `/applications delete name:<name>` | Delete an application |
| `/applications activate name:<name>` | Activate and post application panel |
| `/applications show` | View all applications and details |
| `/applications help` | Display help guide |

## ❓ Question Management

| Command | Description |
|---------|-------------|
| `/applications addquestion appname:<name> question:<text>` | Add a question (max 5) |
| `/applications removequestion appname:<name> index:<number>` | Remove a question by index |

## 📢 Channel Configuration

| Command | Description |
|---------|-------------|
| `/applications setmainchannel appname:<name> channel:<#channel>` | Set where users apply |
| `/applications setresponsechannel appname:<name> channel:<#channel>` | Set where staff review |

## 🎭 Role Management

| Command | Description |
|---------|-------------|
| `/applications setrole appname:<name> type:accept role:<@role>` | Set role for accepted applications |
| `/applications setrole appname:<name> type:deny role:<@role>` | Set role for denied applications |
| `/applications removerole appname:<name> type:accept` | Remove accept role |
| `/applications removerole appname:<name> type:deny` | Remove deny role |

## 🚀 Quick Setup Example

```bash
# Create
/applications create name:Staff Application

# Add Questions
/applications addquestion appname:Staff Application question:What is your age?
/applications addquestion appname:Staff Application question:Why do you want to join?

# Configure Channels
/applications setmainchannel appname:Staff Application channel:#applications
/applications setresponsechannel appname:Staff Application channel:#reviews

# Set Roles
/applications setrole appname:Staff Application type:accept role:@Staff
/applications setrole appname:Staff Application type:deny role:@Rejected

# Activate
/applications activate name:Staff Application
```

## ⚡ Key Features

- ✅ Up to 5 custom questions per application
- ✅ Automatic role assignment on accept/deny
- ✅ Beautiful interactive application panel
- ✅ Modal-based form submission
- ✅ DM notifications to applicants
- ✅ One-click accept/deny buttons for staff
- ✅ Multiple applications per server

## 🔒 Required Permissions

**Bot:** Manage Roles, Send Messages, Embed Links  
**User:** Manage Guild

---

*For detailed documentation, see APPLICATION_SYSTEM_GUIDE.md*

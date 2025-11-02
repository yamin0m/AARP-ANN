# Discord Application System - Complete Guide

## Overview
The Discord Application System allows server administrators to create customizable application forms with questions, manage submissions, and automatically assign roles based on acceptance or denial.

## Features
✅ **Customizable Applications** - Create multiple application types with unique names  
✅ **Custom Questions** - Add up to 5 questions per application  
✅ **Role Management** - Automatically assign roles on accept/deny  
✅ **Channel Configuration** - Separate channels for applications and reviews  
✅ **Interactive Panel** - Beautiful embed with "Apply Now" button  
✅ **Modal Forms** - User-friendly application submission  
✅ **Accept/Deny System** - Review applications with one-click buttons  
✅ **DM Notifications** - Automatic notifications to applicants  

---

## Setup Guide

### Step 1: Create an Application
```
/applications create name:<application-name>
```
**Example:** `/applications create name:Staff Application`

Creates a new application with the specified name.

---

### Step 2: Add Questions
```
/applications addquestion appname:<application-name> question:<question-text>
```
**Example:** `/applications addquestion appname:Staff Application question:What is your age?`

- You can add up to **5 questions** per application
- Each question can be up to **45 characters**
- Questions appear in the order they are added

---

### Step 3: Set Main Channel
```
/applications setmainchannel appname:<application-name> channel:<channel>
```
**Example:** `/applications setmainchannel appname:Staff Application channel:#applications`

This is where users will see the application panel and click "Apply Now".

---

### Step 4: Set Response Channel
```
/applications setresponsechannel appname:<application-name> channel:<channel>
```
**Example:** `/applications setresponsechannel appname:Staff Application channel:#staff-reviews`

This is where staff will review and accept/deny applications.

---

### Step 5: Set Roles (Optional but Recommended)
```
/applications setrole appname:<application-name> type:<accept/deny> role:<@role>
```

**Examples:**
- `/applications setrole appname:Staff Application type:accept role:@Staff Member`
- `/applications setrole appname:Staff Application type:deny role:@Rejected`

**Accept Role:** Automatically assigned when an application is accepted  
**Deny Role:** Automatically assigned when an application is denied (optional)

---

### Step 6: Activate the Application
```
/applications activate name:<application-name>
```
**Example:** `/applications activate name:Staff Application`

This posts the application panel in the main channel with an "Apply Now" button.

**Requirements before activation:**
- ✅ At least 1 question added
- ✅ Main channel set
- ✅ Response channel set

---

## Managing Applications

### View All Applications
```
/applications show
```
Displays all applications with their:
- Status (Active/Inactive)
- Questions
- Main Channel
- Response Channel
- Accept Role
- Deny Role

---

### Remove a Question
```
/applications removequestion appname:<application-name> index:<number>
```
**Example:** `/applications removequestion appname:Staff Application index:2`

Removes the question at the specified index (starting from 0).

---

### Remove a Role
```
/applications removerole appname:<application-name> type:<accept/deny>
```
**Example:** `/applications removerole appname:Staff Application type:accept`

Removes the accept or deny role configuration.

---

### Delete an Application
```
/applications delete name:<application-name>
```
**Example:** `/applications delete name:Staff Application`

Permanently deletes the application and all its settings.

---

## User Experience

### How Users Apply
1. User sees the application panel in the main channel
2. Clicks the **"Apply Now"** button
3. A modal form appears with all the questions
4. User fills out the form and submits
5. User receives a confirmation message
6. Application is sent to the response channel for review

### How Staff Review Applications
1. Application appears in the response channel as an embed
2. Embed shows all questions and answers
3. Staff click **✅ Accept** or **❌ Deny**
4. Applicant receives a DM notification
5. If roles are configured, they are automatically assigned
6. Buttons are disabled after action is taken

---

## Example Setup Workflow

```bash
# 1. Create the application
/applications create name:Moderator Application

# 2. Add questions
/applications addquestion appname:Moderator Application question:What is your age?
/applications addquestion appname:Moderator Application question:Why do you want to be a moderator?
/applications addquestion appname:Moderator Application question:Do you have prior experience?
/applications addquestion appname:Moderator Application question:How many hours can you moderate daily?
/applications addquestion appname:Moderator Application question:What timezone are you in?

# 3. Set channels
/applications setmainchannel appname:Moderator Application channel:#apply-here
/applications setresponsechannel appname:Moderator Application channel:#mod-reviews

# 4. Set roles
/applications setrole appname:Moderator Application type:accept role:@Moderator
/applications setrole appname:Moderator Application type:deny role:@Denied

# 5. Activate
/applications activate name:Moderator Application
```

---

## Permissions Required

**Bot Permissions:**
- `Manage Roles` - To assign accept/deny roles
- `Send Messages` - To post application panels
- `Embed Links` - To create embeds
- `Use Application Commands` - For slash commands

**User Permissions:**
- `Manage Guild` - Required to use `/applications` commands

---

## Troubleshooting

### "Could not assign role"
- Ensure the bot's role is **higher** than the roles being assigned
- Check that the bot has `Manage Roles` permission
- Verify the role still exists in the server

### "Application not found"
- Check the exact spelling of the application name
- Use `/applications show` to see all applications

### "Can't add more than 5 questions"
- Each application is limited to 5 questions
- Remove a question before adding a new one

### "Could not DM the user"
- User has DMs disabled
- User is not in the server anymore
- The role will still be assigned if configured

---

## Database Structure

Applications are stored in MongoDB with the following schema:

```javascript
{
  guildId: String,           // Server ID
  appName: String,           // Application name
  questions: Array,          // Array of question strings
  isActive: Boolean,         // Active status
  mainChannel: String,       // Channel ID for application panel
  responseChannel: String,   // Channel ID for reviews
  acceptRole: String,        // Role ID to assign on accept
  denyRole: String          // Role ID to assign on deny
}
```

---

## Tips & Best Practices

1. **Keep questions concise** - 45 character limit ensures clarity
2. **Use descriptive names** - Makes managing multiple applications easier
3. **Set both roles** - Helps track who has applied
4. **Separate channels** - Keep applications organized
5. **Test first** - Create a test application before going live
6. **Regular reviews** - Check the response channel frequently
7. **Clear communication** - Let users know what to expect

---

## Support

For help with the application system:
```
/applications help
```

For additional support, contact your bot administrator.

---

## Version Information
- **Version:** 2.0
- **Last Updated:** November 2, 2025
- **Features Added:** Role management system (accept/deny roles)

# 📚 SP-016: Git Branching, Merging & Team Collaboration

## 🎯 Learning Objectives

Understand:

- Main branch
- Development branch
- Feature branches
- Hotfixes
- Merge workflows
- Merge conflicts
- Team collaboration

---

# 🌳 Branch Types

## Main

🏆 Golden Branch

Production ready.

---

## Development

🔨 Working branch.

Used for active development.

---

## Feature Branch

🚀 New functionality.

Examples:

- feature-login
- feature-api

---

## Hotfix Branch

🚨 Production fixes.

Examples:

- hotfix-authentication
- hotfix-security

---

# 🏗️ Team Workflow

Main

↓

Development

↓

Feature Branch

↓

Commit

↓

Push

↓

Pull Request

↓

Review

↓

Merge

↓

Main

---

# 🔀 Merge

Combines branches together.

Example:

`git merge feature-login`

---

# ⚡ Fast Forward Merge

Main contains no extra commits.

Git simply moves forward.

Simple.

Clean.

---

# ⚠️ Merge Conflict

Occurs when two developers modify the same lines.

Git asks:

"Which version should I keep?"

---

# ✅ Conflict Resolution

Open file

↓

Review both versions

↓

Choose correct version

↓

Remove markers

↓

git add

↓

git commit

Conflict resolved.

---

# 🧼 Daily Git Hygiene

Every Morning:

Switch To Main

↓

Pull Latest Changes

↓

Switch To Development

↓

Merge Main

↓

Start Work

Repeat throughout day.

---

# 🧠 Solutionist Wisdom

Most merge conflicts are not technical problems.

They are communication problems arriving in technical form.

# 🤝 Practical Labs: Synchronisation & Collaboration 

## 🎯 Why These Labs Matter

Most Git tutorials teach:

- git add
- git commit
- git push

Real engineers spend just as much time keeping repositories synchronised.

Understanding how developers stay in sync is one of the most important Git skills.

---

## 🔄 Fetch vs Pull

### Git Fetch

Downloads information from GitHub without changing local files.

Visual:

🌍 GitHub
    ↓
📦 Download Information
    ↓
💻 Local Repository

Purpose:

- Review incoming changes safely
- Check what has changed before updating

---

### Git Pull

Downloads changes and applies them locally.

Visual:

🌍 GitHub
    ↓
📥 Download
    ↓
🔀 Merge
    ↓
💻 Updated Repository

Purpose:

- Bring local repositories up to date
- Synchronise with team members

---

## 🚀 Collaboration Workflow

Modern Git collaboration follows this pattern:

Developer
    ↓
Fetch
    ↓
Review Changes
    ↓
Pull
    ↓
Develop
    ↓
Commit
    ↓
Push

---

## 🏢 Real Company Scenario

Imagine:

👨 Joel
👩 Sarah

Both work from separate machines.

GitHub acts as the central source of truth.

Visual:

👨 Developer A
      │
      ▼

🌍 GitHub Repository

      ▲
      │

👩 Developer B

Both developers must regularly synchronise with GitHub to avoid conflict.

---

## 🧠 Solutionist Insight

Git is not a file storage system.

Git is a collaboration system.

The goal is not merely saving files.

The goal is synchronising people.

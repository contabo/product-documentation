---
title: "Multi-Project"
slug: "multi-project"
description: "Contabo Multi-Project (Labs): group VPS instances into projects using _project: tags, filter the VPS list by project, scope and limitations."
lead: "Group VPS instances into projects and filter the VPS list by project. Multi-Project is in Labs."
date: 2026-11-30
lastmod: 2026-11-30
draft: false
weight: 30
toc: true
---

## Overview

Multi-Project lets you group your VPS instances into projects in the Control Panel. A project is a label on an instance: selecting a project shows only the instances in it. Multi-Project is in [Labs](/docs/account-management/product-lifecycle/): it has no SLA and is released to collect early feedback. It is built on the Tags API, which is stable and not part of Labs.

---

## Scope

| Aspect | Details |
|---|---|
| **Products** | VPS instances. Other products and resources, such as images and Object Storage, cannot be grouped or filtered by project |
| **Projects per account** | Unlimited |
| **Projects per instance** | An instance can be in several projects |
| **Default view** | No project selected: all instances are shown |
| **New instances** | Not in a project. Projects cannot be assigned at checkout |
| **Management** | Control Panel. Projects are tags and can also be set through the API |

---

## Working with Projects

- **Feedback:** a Labs notice with a Share feedback link is shown in the Control Panel, and the project switcher carries a Labs label.
- **Switch project:** the project switcher lists All instances and the projects, sorted alphabetically. Selecting a project shows only its instances; All instances removes the filter. Once there are more than 7 projects, the project list can be filtered by typing. The switcher is part of the VPS list; it is not a global project switch for the whole Control Panel.
- **Create a project:** from the project switcher with New project, or from an instance while editing its projects. The New project dialog takes the project name.
- **Assign instances:** add a single instance to projects, or select several instances and edit their projects together. The Edit projects dialog shows the current projects, the other projects and New project, with an inline input to add a project. Once there are more than 7 other projects, that list can be filtered by typing.
- **Project column:** the VPS list shows the projects of each instance in a Project column.
- **Empty states:** a project without instances shows "No instances in [project name] yet" with an add instances button that opens the instance table. The Edit projects dialog shows a hint when the instance is not in a project yet, when there are no other projects, and when there are no projects yet.
- **Login:** after login no project is selected.

---

## Projects and Tags

A project is a tag with the name `_project:<name>`. The Control Panel shows only the name after the prefix. Project tags are normal tags: they can be created and assigned through the Tags API and tools that use it, such as Terraform or OpenTofu, and they appear in the same tag list as other tags.

Tags that do not start with `_project:` are not shown as projects.

> **Warning:** Multi-Project is in Labs and this functionality might change in the future, including the tagging schema. Do not build API automation for your own project management on the `_project:` tagging schema.

---

## Limitations & Notes

These are limitations of the Labs release. We are looking for customer feedback on Multi-Project; the feedback link is available in the Control Panel in the areas where Multi-Project is used.

- Not available in Labs: project colors, descriptions, a default project, metadata, billing per project, project permissions in the Control Panel, API changes, and products other than VPS.
- The project filter applies to the VPS list only. It does not filter images or Object Storage.

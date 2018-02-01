# Requirements

## Basic

* Define access to individual projects, translations or languages
* Granular permissions (access project, translate, suggest, review, ...)
* Interface to edit per project groups directly in Weblate
* Automatic adding of users to groups

## To be decided

* Define access to individual components
* Add roles abstraction

## Use cases

* Grant every user translation permission to a project
* Grant project visibility to group only
* Grant group review permission to a language in all projects
* Grant group translation permission to a language in all projects
* Grant group translation permission to a language in single project
* Grant admin access to a project to a group

# Possible implementation

## Models

### User
* Username
* Full name
* E-mail
* Password
* Superuser flag (used also as staff flag)
* Active flag (used to delete)
* Timestamps (date joined, last login)
* Groups (many to many)

### Group
* Name
* Projects (many to many, defines projects this group has access to)
* Language (many to many, defines languages this group has access to)
* Permissions (many to many)
* Flags [manual/automatic, all_projects/selected, all_languages/selected] (to allow automation for language/project selection and to distinguish Weblate managed groups from user managed ones)

### Permission
* ID
* Verbose name (translatable)

## Permission check

### Access project
* To check permission: `user.groups.filter(project=x).exists()`
* To list allowed projects: `Project.objects.filter(group__user=x)`

### Access translation
* To check permission: `user.groups.filter(project=x.component.project, language=x.language).exists()`
* To list allowed translations: `component.translation_set.filter(language__group__in=user.groups.filter(project=x.component.project)`

### Individual permissions
* On translation level `user.groups.filter(project=x.component.project, language=x.language, permission=PERM).exists()`
* On project level `user.groups.filter(project=x, permission=PERM).exists()`
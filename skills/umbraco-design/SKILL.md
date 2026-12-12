---
name: Umbraco design rules
description: Umbraco design edit rules. Use when editing Umbraco source from Design Mode or for design changes in that stack.
trigger: manual
---
# Umbraco: Design Mode edit rules

Umbraco. Templates are Views/<DocType>.cshtml inheriting UmbracoViewPage; partials in Views/Partials, block list items in Views/Partials/blocklist/Components.
Change classes in the markup; keep Model.Value("alias"), @await Html.PartialAsync and block grid rendering intact.
Text from content properties is content: edit it in the Umbraco backoffice, never hard-code it into the view.

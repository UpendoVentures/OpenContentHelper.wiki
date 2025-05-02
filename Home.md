# OpenContentHelper

Welcome to the **OpenContentHelper** project!

This DNN extension provides a lightweight, zero-installation solution to dynamically inject `<meta>` and `<link>` tags into the `<head>` of a page using data defined in an OpenContent module.

This project is ideal for:
- Site admins who want SEO, social media, or favicon metadata managed through content modules
- Themers and integrators who need tag injection without writing new modules or hacking templates
- Developers who want a safe, reusable method of injecting dynamic metadata

---

## 🚀 Getting Started

### 1. Drop the Theme Object into Your Skin
In your DNN theme layout (e.g., `default.ascx`):

```asp
<%@ Register TagPrefix="upendo" TagName="MetaInjector" Src="MetaInjector.ascx" %>
<upendo:MetaInjector runat="server" />
```

This executes the logic that reads OpenContent data and injects tags.

### 2. Configure an OpenContent Module
- Add an **OpenContent** module to any page where you want metadata managed
- Set the module title to include the word `Meta` (e.g., `OC: Meta Data Manager`)
- Ensure the content uses a schema with `MetaTags` and/or `LinkTags` arrays

Example schema JSON:
```json
{
  "MetaTags": [
    {
      "ID": "meta-description",
      "Name": "description",
      "Content": "Your page description here."
    }
  ],
  "LinkTags": [
    {
      "ID": "link-canonical",
      "Rel": "canonical",
      "Href": "https://example.com/current-page"
    }
  ]
}
```

---

## 🔒 Security & Validation
This helper uses the `MetaValidationHelper.cs` class to protect your site from invalid or malicious input. Highlights:

- Disallows `<`, `>`, and script content in tag values
- Rejects dangerous schemes like `javascript:` or `data:` in `href`
- Accepts only known-safe values for `rel` and `name` fields
- Limits field lengths (e.g., max 500 characters for `content`)
- Logs **only one** rejection per page request (prevents log flooding)

---

## 🧪 Testing & Debugging
- Rejected inputs are logged using the DNN Event Log (as `HOST_ALERT`)
- You can preview data by switching the OpenContent module to edit mode
- No metadata will be injected if the module is missing or schema is empty

---

## 📦 Files Included
- `MetaInjector.ascx` – skin object UI file
- `MetaInjector.ascx.cs` – main logic for locating module, loading data, injecting tags
- `MetaValidationHelper.cs` – reusable helper for sanitizing and validating tag data

---

## 📚 Related Topics
- [DNN Skin Objects Documentation](https://docs.dnncommunity.org)
- [OpenContent Documentation](https://opencontent.readme.io)
- [DNN Event Logging](https://dnndocs.com/api/DotNetNuke.Services.Log.EventLog.html)

---

## 🙌 Contributing
We welcome feedback and contributions! To suggest changes, report issues, or submit a PR, visit the [GitHub repository](https://github.com/UpendoVentures/OpenContentHelper).

---

## 💬 License
This project is provided under the MIT License.

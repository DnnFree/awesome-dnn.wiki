# Skin Objects

### BREADCRUMB
```
<%@ Register TagPrefix="dnn" TagName="BREADCRUMB" Src="~/Admin/Skins/Breadcrumb.ascx" %>
```
- CssClass (String) - Sets the CSS class used to render this skin object
- Separator (String) - Defines the separator to be used in between links
- RootLevel (Integer) - Defines from what level in the page hierarchy the breadcrumb should render
- UseTitle (Boolean) `True,False` - Defines whether to use the page Name or the page Title

### LOGO
```
<%@ Register TagPrefix="dnn" TagName="LOGO" Src="~/Admin/Skins/Logo.ascx" %>
<dnn:LOGO runat="server" id="dnnLogo" CssClass="logo-img" LinkCssClass="logo" />
```

- BorderWidth (String) - Sets the border width of the logo image
- CssClass (String) - Sets a CSS class on the logo
- LinkCssClass (String) - Sets a CSS class on the hyperlink
- InjectSvg (Boolean) - If set to true, the control will read the contents of the Logo file, look for an svg tag, and inject it directly into hyperlink
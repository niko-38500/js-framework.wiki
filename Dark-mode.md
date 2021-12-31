# init dark mode

* This framework active the dark mode by passing the attribute dark to the &lt;html> tag

* The theme colors is into the file ``` assets/style/theme/_theme-color.scss ```
  * to get the color after use : ``` var(--colorThemeName) ```

* The theme used is saved in local storage, so even if you refresh the page, you remain in the mode you chose

You can handle the dark mode like that : 
```ts
toggleDarkMode() {
  const isDark = document.documentElement.getAttribute("dark");
  if (isDark === "") {
    document.documentElement.removeAttribute("dark");
    return;
  }
  document.documentElement.setAttribute("dark", "");
}
```
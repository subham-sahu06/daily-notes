# GTK4 button text colour
- Setting color on a button is not enough. Themes can style the inner label.
- Fix: also set colour on 'button.class label'.
- Test with XDG_CONFIG_HOME=/tmp/clean GTK_THEME=Adwaita to avoid ~/.config/gtk-4.0/gtk.css.

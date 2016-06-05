Checklist of steps to follow when preparing a new release of the DITA-OT documentation on the project website: [www.dita-ot.org][1].

1. Copy `dev` folder to `X.y` folder for new release version
2. Increment version numbers in configuration file `_config.yml`
    * {{site.release}} → 2.2
    * {{site.version}} → 2.2.5
    For 2-digit _(non-maintenance)_ releases, set
    {{site.version}} = {{site.release}}.
3. Verify download links in `download.html` against GitHub tag/release URLs. 
4. Add link to previous maintenance release in `download.html`.
5. Link to latest release in **Documentation** menu in `_includes/header.html`.

[1]:    http://www.dita-ot.org

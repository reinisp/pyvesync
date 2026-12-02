# Why there is a Home Assistant integration in a library fork

This directory exists only on the `override/3.4.2-n451s` branch and is **not**
part of the upstream pull request ([webdjoe/pyvesync#654](https://github.com/webdjoe/pyvesync/pull/654),
branch `feat/luh-n451s-weu`).

`custom_components/vesync` is a byte-for-byte copy of
`homeassistant/components/vesync` at Home Assistant tag `2026.11.0`, with one
line changed: its `requirements` points at a tarball of **this repository**
rather than `pyvesync==3.4.2`.

That is the whole trick. A Home Assistant custom integration overrides the
bundled one of the same domain, and Home Assistant installs its `requirements`
itself — so pointing the component here is what makes Home Assistant run this
fork of the library instead of the released one.

Keeping both halves in one repository means **one tag pins both**:
`ha-2026.11-n451s` is the library *and* the component that asks for it.

Delete this branch once the upstream PR ships in a Home Assistant release.

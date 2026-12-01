# Sonic Frameworks Doctools Release Notes

Sonic Frameworks Doctools builds the help manuals that come with SonicDE apps.

## Unreleased

- Help manuals are built with SonicDE's own manual settings even when KDE's are installed on the same system.
- Norwegian Bokmål manuals now show their headings, notes and page footers in Norwegian instead of English.
- Behind the scenes: the package builds without warnings.

## 6.31.0.1 (2026-11-10)

- New tool, `docbook2markdown6`: turns the reference documentation of SonicDE's libraries into pages for the SonicDE website, laid out like Qt's own reference (class pages with their requirements, summaries and member documentation, and module pages), with links to Qt's documentation for Qt types. Several libraries combine into one reference with a page listing them all. As on Qt's site, each class also gets a list of all its members, including inherited ones, and a separate page for its deprecated members, and QML types are listed apart from C++ classes.
- The help-manual tools now report their messages the SonicDE way, and also to the system journal where one runs. Their errors still appear in the build output, so a failing manual build shows why.

## 6.31.0 (2026-10-20)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.30.0 (2026-09-12)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.29.0 (2026-08-07)

- Behind the scenes: restored the code formatting settings and added support for developers' code-navigation tools.

## 6.28.0 (2026-06-24)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.26.0 (2026-05-01)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.25.0 (2026-04-03)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

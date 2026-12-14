# Sitecore PowerShell Extensions Documentation

This repository contains the documentation guide for the Sitecore PowerShell Extensions (SPE) module.

## Project Overview

**Project Type**: Documentation / GitBook
**Technology**: GitBook-based documentation
**Purpose**: Comprehensive documentation for the Sitecore PowerShell Extensions module

## About SPE

The Sitecore PowerShell Extensions (SPE) is a Sitecore development accelerator that provides:

- Command line interface (CLI) for Sitecore
- Integrated Scripting Environment (ISE)
- PowerShell-based automation for Sitecore tasks
- Content management and reporting tools

**Note:** SPE is built by creating a custom Windows PowerShell 5 provider where the underlying code interacts with the Sitecore API. While the provider closely follows the filesystem provider, there are some situations in which commands, such as `Get-Item` and `Get-ChildItem`, deviate from the typical behavior. Many custom commands are only known in the context of Sitecore, such as `Publish-Item`.

## Repository Structure

- `SUMMARY.md` - Table of contents for the book and required for the navigation to work properly.
- `/appendix/` - Appendix sections covering common topics (language, indexing, packaging, security, session)
- `/modules/` - Documentation for SPE modules and integration points
- `/interfaces/` - Documentation for user interfaces (Console, ISE, Interactive Dialogs)
- `/security/` - Security hardening and best practices
- `/.gitbook/assets/` - Screenshots and images used in documentation
- `/gitbook/` - GitBook configuration and theme files

## Key Documentation Areas

1. **Installation & Setup** - Getting started with SPE
2. **Security** - Critical security configurations and best practices
3. **Interfaces** - Console, ISE, and interactive dialogs
4. **Integration Points** - Reports, toolbox, content editor extensions
5. **Remoting** - Remote automation capabilities
6. **Modules** - Bundled tools and extensions

## Development Team

- Adam Najmanowicz (@adamnaj)
- Michael West (@michaelwest101)

## Documentation Guidelines

- Use GitBook markdown format
- Include screenshots in `.gitbook/assets/` directory
- Follow existing documentation structure and style
- Reference Sitecore API and PowerShell cmdlets accurately
- Keep security warnings prominent for sensitive features
- Never remove a page that is publicly available, meaning live on <https://doc.sitecorepowershell.com> (check `https://doc.sitecorepowershell.com/sitemap-pages.xml` or request the URL). When a feature is removed or replaced, rewrite the page in place or reduce it to a short note linking to its replacement, and keep its path in `SUMMARY.md`. A page that exists only on an unpublished branch (for example `release/*`) can be renamed, merged or removed; update every link to it in the same commit
- Screenshots: capture from the local Docker stack (`https://spe.dev.local`) on a build matching the documented release. Stage sample items and short example scripts so the feature is shown in use, widen the Content Editor tree pane so item names are readable, and keep the window size consistent across a set. Apply a light blur to any secret value visible in a shot (shared secrets, passwords, tokens), even sample values from the local stack

## Commits

- No AI attribution in commit messages or pull request descriptions: no `Claude-Session:` trailer, no `Co-Authored-By` line naming an AI, no "Generated with" footer.

## Important Notes

- SPE should NOT be installed on Content Delivery (CD) instances
- SPE should NOT be deployed on internet-facing servers
- Security configurations are critical - documented in `/security/README.md`
- The module provides powerful capabilities that require proper security hardening

## Links

- Main Repository: https://github.com/SitecorePowerShell/Console
- Documentation: https://github.com/SitecorePowerShell/Book
- Slack: #module-spe on Sitecore Community Slack

# Welcome to Netloy Wiki

**Netloy** is a cross-platform .NET application packaging tool that simplifies the process of creating professional installers and packages for Windows, Linux, and macOS with a single configuration file.

## 📚 Documentation Sections

### Getting Started

- [Installation](Installation) - Install Netloy and set up your environment
- [Getting Started Guide](Getting-Started) - Create your first package in 5 minutes
- [Configuration File Basics](Configuration-File-Basics) - Understanding the `.netloy` file structure

### Configuration

- [Configuration Reference](Configuration-Reference) - Complete guide to all `.netloy` file options
- [Macro System](Macro-System) - Using template variables (`<APP_VERSION>`, `<PUBLISH_OUTPUT_DIRECTORY>`, etc.)
- [Icon Management](Icon-Management) - Working with icons and automatic generation
- [Desktop Integration](Desktop-Integration) - Shortcuts, file associations, and context menus

### Package Types

- [Package Types Overview](Package-Types) - Supported formats and platforms

### Advanced Topics

- [Command Line Reference](Command-Line-Reference) - All CLI arguments and flags
- [Post-Publish Scripts](Post-Publish-Scripts) - Automating custom build steps with Bash/PowerShell/Batch
- [.NET Framework Support](NET-Framework-Support) - Building packages for .NET Framework projects
- [Building Without dotnet publish](Building-Without-Dotnet-Publish) - Using existing binaries

## 🚀 Quick Links

- **[GitHub Repository](https://github.com/adel-bakhshi/Netloy)** - Source code and releases
- **[Report an Issue](https://github.com/adel-bakhshi/Netloy/issues)** - Bug reports and feature requests
- **[Discussions](https://github.com/adel-bakhshi/Netloy/discussions)** - Ask questions and share ideas

## 🎯 Quick Start

New to Netloy? Start here:

1. **[Install Netloy](Installation)** - Get the tool installed on your system
2. **[Create a configuration file](Getting-Started#creating-your-first-configuration)** - Run `netloy --new conf`
3. **[Build your first package](Getting-Started#building-your-first-package)** - Run `netloy -t <type> -r <runtime>`

## 📖 About This Wiki

This wiki provides comprehensive documentation for Netloy. Each page includes detailed explanations, examples, and best practices.

### Contributing to Documentation

Found a typo or want to improve the docs? Contributions are welcome! You can:

- Edit any wiki page directly using the "Edit" button (requires GitHub account)
- Open an issue on the [main repository](https://github.com/adel-bakhshi/Netloy/issues) to suggest improvements
- Join the [discussion](https://github.com/adel-bakhshi/Netloy/discussions) to share feedback

---

**Last Updated:** December 2025  
**Netloy Version:** 1.0.0+

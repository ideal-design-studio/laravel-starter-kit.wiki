The `install:frontend` command simplifies the process of setting up Tailwind CSS and selected frontend components for your Laravel application. It offers an interactive installation process and allows you to choose your package manager, install Tailwind CSS, and pick a frontend stack.

## Usage

To run installation, use the following Artisan command:

`php artisan install:frontend`

This command will guide you through the process of setting up your Laravel application with Tailwind CSS and various frontend stacks.

## Features

1. **Choose a Package Manager:** You can select your preferred package manager from the available options, making it easy to integrate with your project's requirements.

2. **Install Tailwind CSS:** This command will handle the installation of Tailwind CSS, including dependencies such as PostCSS and Autoprefixer. It will also generate a basic Tailwind CSS configuration file.

3. **Select a Frontend Stack:** You can choose from several frontend stacks or opt for no additional stack. Supported stacks include:

  * **AlpineJS + HTMX:** Installs Alpine.js and HTMX for dynamic frontend interactions.
  * **LiveWire:** Installs Laravel Livewire for real-time, dynamic interfaces.
  * **InertiaJS + Svelte:** Install Inertia.js and Svelte, a powerful combination for single-page applications.

4. **Flexible Configuration:** The command streamlines configuration tasks, ensuring that your application is set up correctly for your chosen frontend stack.
5. **Integration with Package Managers:** The command works seamlessly with popular package managers like NPM, Yarn, and more.

## Configuration

The command automates many configuration tasks, such as generating configuration files for Tailwind CSS and setting up the scripts necessary to run your frontend stack. It also guides you in configuring the package manager scripts for development and production builds.

# 🚀 DynamicFormUpdater

### Simplify Dynamic Form Updates with JavaScript & AJAX

[![GitHub stars](https://img.shields.io/github/stars/abdulbarishaikh/DynamicFormUpdater?style=for-the-badge)](https://github.com/abdulbarishaikh/DynamicFormUpdater/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/abdulbarishaikh/DynamicFormUpdater?style=for-the-badge)](https://github.com/abdulbarishaikh/DynamicFormUpdater/network)
[![GitHub issues](https://img.shields.io/github/issues/abdulbarishaikh/DynamicFormUpdater?style=for-the-badge)](https://github.com/abdulbarishaikh/DynamicFormUpdater/issues)
[![GitHub license](https://img.shields.io/github/license/abdulbarishaikh/DynamicFormUpdater?style=for-the-badge)](LICENSE)

**DynamicFormUpdater** is a lightweight JavaScript utility designed to make dynamic form updates easier using events, AJAX requests, and configurable data mapping.

Stop writing repetitive event handlers and AJAX logic for every dependent form field. Configure your source element, target element, and data — and let DynamicFormUpdater handle the updates.

---

## ✨ Features

- ⚡ Dynamically update form elements.
- 🔄 Fetch data using AJAX requests.
- 🎯 Support for dependent dropdowns.
- 🧩 Configurable source and target elements.
- 📦 Populate dropdowns using static or API data.
- 🎨 Customize option labels and values.
- 🧹 Clear existing options before updating.
- 🎧 Support for multiple DOM events.
- 🔧 Simple configuration-based implementation.

---

## 💡 Why DynamicFormUpdater?

Imagine you have a form with Country, State, and City dropdowns.

Normally, you need to write separate event handlers and AJAX requests to update each dropdown.

With DynamicFormUpdater, you can simplify this process using reusable configurations.

### Without DynamicFormUpdater

```javascript
$('#country').on('change', function () {
    $.ajax({
        url: '/get-states',
        data: {
            countryId: $(this).val()
        },
        success: function (data) {
            $('#state').empty();

            data.forEach(function (item) {
                $('#state').append(
                    $('<option>', {
                        value: item.id,
                        text: item.name
                    })
                );
            });
        }
    });
});
```

### With DynamicFormUpdater

```javascript
const updater = new DynamicFormUpdater(
    '#country',
    {
        element: '#state',
        url: '/get-states',
        requestParameters: {
            method: 'GET'
        },
        makeEmpty: true,
        labelText: 'name',
        labelValue: 'id'
    },
    'change'
);
```

**Less repetitive code. More reusable logic.**

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/abdulbarishaikh/DynamicFormUpdater.git

cd DynamicFormUpdater
```

### 2. Include jQuery

```html
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
```

### 3. Include DynamicFormUpdater

Include the main JavaScript file from the repository in your HTML file.

```html
<script src="path/to/DynamicFormUpdater.js"></script>
```

> Note: The project currently uses JavaScript and jQuery. npm installation and framework-specific integrations are planned.

---

## 🚀 Quick Start

### Example 1: Update dropdown using static data

```javascript
const updater = new DynamicFormUpdater(
    '#select1',
    {
        element: '#select2',
        labelText: 'username',
        labelValue: 'id',
        data: [
            {
                optionLabel: 'John',
                optionValue: '1'
            },
            {
                optionLabel: 'David',
                optionValue: '2',
                isSelected: true
            }
        ]
    },
    'change'
);
```

### Example 2: Update dropdown using AJAX

```javascript
const updater = new DynamicFormUpdater(
    '#select1',
    {
        element: '#select2',
        url: 'https://jsonplaceholder.typicode.com/users',
        requestParameters: {
            method: 'GET'
        },
        makeEmpty: true,
        labelText: 'username',
        labelValue: 'id'
    },
    'change'
);
```

### HTML

```html
<select id="select1">
    <option value="">Select an option</option>
    <option value="1">Option 1</option>
</select>

<select id="select2">
    <option value="">Select a value</option>
</select>
```

---

## ⚙️ Configuration Options

| Option | Description |
|---|---|
| `element` | Target element to update |
| `url` | API endpoint for fetching data |
| `requestParameters` | AJAX request configuration |
| `makeEmpty` | Clears existing target options |
| `labelText` | Property used for option text |
| `labelValue` | Property used for option value |
| `data` | Static data for populating elements |
| `events` | Events that trigger updates |

---

## 🎧 Supported Events

DynamicFormUpdater supports the following documented event types:

- `change`
- `input`
- `click`
- `focus`
- `blur`
- `focusin`
- `focusout`
- `select`
- `keydown`
- `keypress`
- `keyup`

---

## 🔧 Available Methods

| Method | Description |
|---|---|
| `change()` | Handles configured form events |
| `sendRequest()` | Sends an AJAX request |
| `addData(data)` | Adds data to the target element |

---

## 🌐 Framework Compatibility Roadmap

We aim to make DynamicFormUpdater accessible across modern frontend frameworks.

| Framework | Status |
|---|---|
| JavaScript / jQuery | Current implementation |
| Vanilla JavaScript | Planned |
| React | Planned |
| Vue.js | Planned |
| Angular | Planned |
| TypeScript | Planned |

---

## 🗺️ Roadmap

- [ ] Improve core JavaScript architecture.
- [ ] Add comprehensive error handling.
- [ ] Add asynchronous request support.
- [ ] Improve Vanilla JavaScript compatibility.
- [ ] Introduce React integration.
- [ ] Introduce Vue.js integration.
- [ ] Introduce Angular integration.
- [ ] Add TypeScript support.
- [ ] Publish on npm.
- [ ] Create interactive demos.
- [ ] Improve automated test coverage.
- [ ] Expand documentation.

---

## 🤝 Contributing

Contributions are always welcome!

If you have an idea, bug fix, or feature improvement, feel free to contribute.

### How to contribute

1. Fork this repository.
2. Create a new branch.

```bash
git checkout -b feature/your-feature
```

3. Make your changes.
4. Commit your changes.

```bash
git commit -m "Add: your feature"
```

5. Push your branch.

```bash
git push origin feature/your-feature
```

6. Open a Pull Request.

---

## 🐛 Bug Reports & Feature Requests

Found a bug or have an idea?

[Create an Issue](https://github.com/abdulbarishaikh/DynamicFormUpdater/issues)

Your feedback helps make DynamicFormUpdater better!

---

## ⭐ Support the Project

If you find DynamicFormUpdater useful:

- ⭐ Star this repository.
- 🍴 Fork it and experiment.
- 🐛 Report bugs.
- 💡 Suggest new features.
- 🤝 Contribute improvements.
- 📢 Share it with other developers.

Every star, contribution, and suggestion helps this project grow!

---

## 📄 License

Please check the [LICENSE](LICENSE) file for licensing information.

---

<div align="center">

### ❤️ Built for developers, by developers.

**DynamicFormUpdater**

[GitHub Repository](https://github.com/abdulbarishaikh/DynamicFormUpdater) · [Report an Issue](https://github.com/abdulbarishaikh/DynamicFormUpdater/issues)

</div>

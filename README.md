<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8" />
    <title>Hammer</title>
</head>
    <style>
        body {
            background-color: #1f1f1f;
            color: #ffffff;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        h1 {
            margin: 10px;
        }
        label {
            font-size: 1.5em;
        }
        .text-areas {
            display: flex;
            flex-direction: row;
        }
        #json-input-container, #json-outout-container, #js-output-container {
            margin: 10px;
            width: 30%;
        }
        .json-box {
            width: 100%;
            background-color: #3f3f3f;
            color: #ffffff;
        }
        .container {
            margin: 10px;
        }
    </style>
<body>


    <script>
// Hammer.js - JavaScript implementation of hammer.php logic

/**
 * Configuration and Constants
 */
 const HAMMER_CONFIG = {
    FORM_CLASSES: {
        print_hidden: 'print_hidden',
        letter_content: 'letter_content',
        form_container: 'form_container',
        toggle_button: 'toggle_button'
    },
    FORM_STRINGS: {
        show_letter: 'Show Letter',
        show_form: 'Show Form'
    },
    TYPE_HELPERS: {
        'date-select-input': 'datePickerHelper',
        'radio': 'radioHelper',
        'textarea': 'textareaHelper',
        'select-input': 'selectHelper',
        'checkbox-input': 'checkboxHelper',
        'text-input': 'inputHelper',
        'text-info': 'textInfoHelper',
        'button': 'toggleHelper'
    }
};

/**
 * Utility Functions
 */
const HammerUtils = {
    /**
     * Convert strings to snake_case
     */
    toSnakeCase(string) {
        return string
            .replace(/[\s-]/g, '_')
            .replace(/(?<!^)[A-Z]/g, '_$&')
            .toLowerCase()
            .replace(/_+/g, '_')
            .replace(/^_|_$/g, '');
    },

    /**
     * Check if a specific type exists in form elements recursively
     */
    hasType(typeName, formElements) {
        for (const element of formElements) {
            if (element.type === typeName) {
                return true;
            }
            if (element.children && element.children.length > 0) {
                if (this.hasType(typeName, element.children)) {
                    return true;
                }
            }
        }
        return false;
    },

    /**
     * Validate JSON input
     */
    validateJsonInput(jsonString) {
        if (!jsonString.trim()) {
            throw new Error('Please enter JSON input');
        }
        
        try {
            const parsed = JSON.parse(jsonString);
            if (!parsed.formversion || !parsed.formversion.elements) {
                throw new Error('Invalid JSON structure: missing formversion.elements');
            }
            return parsed;
        } catch (error) {
            throw new Error(`Invalid JSON: ${error.message}`);
        }
    }
};

/**
 * Form Structure Processor
 */
class FormStructureProcessor {
    constructor() {
        this.formStructure = {
            containers: {},
            elements: [],
            ids: {}
        };
    }

    /**
     * Process individual form element
     */
    processElement(element, formStructure = this.formStructure) {
        const name = HammerUtils.toSnakeCase(element.name);
        const uuid = element.uuid;
        
        if (element.children && element.children.length > 0) {
            formStructure.containers[name] = uuid;
            formStructure.ids[name] = {};
            
            // Recursively process children
            for (const child of element.children) {
                const childName = HammerUtils.toSnakeCase(child.name);
                
                if (child.children && child.children.length > 0) {
                    // Child has children - process it recursively first
                    this.processElement(child, formStructure);
                    
                    // Then reference its elements in the parent
                    if (formStructure.ids[childName] && Array.isArray(formStructure.ids[childName])) {
                        formStructure.ids[name][childName] = formStructure.ids[childName];
                    }
                } else {
                    // Child has no children - add directly
                    formStructure.ids[name][childName] = child.uuid;
                }
            }
        } else {
            // No children - add as leaf element
            formStructure.ids[name] = uuid;
        }
    }

    /**
     * Transform form elements to form structure
     */
    transformToFormStructure(formElements) {
        const formStructure = {
            containers: {},
            elements: [],
            ids: {}
        };
        
        for (const element of formElements) {
            this.processElement(element, formStructure);
        }
        
        // Add common form classes and strings
        formStructure.classes = HAMMER_CONFIG.FORM_CLASSES;
        formStructure.strings = HAMMER_CONFIG.FORM_STRINGS;
        
        return formStructure;
    }
}

/**
 * Template Generator
 */
class TemplateGenerator {
    constructor() {
        this.templateElements = {
    head: `/* Debug Header */
debugFlag = 'log';

/* Form init */

function formInit() {
}

/* Data structure */
const elements = `,

    body: `

/* Master Render Method */

function renderForm() {

}

function addListeners() {

}

/* Form specific Functions */


`,

    foot: `

/* Helper Functions */


`,

    toggleHelper: `function initLetterToggle() {
    debug('Initializing letter toggle');
    showClass(false, CLASS_NAMES.LETTER_CONTENT);
    const toggleButton = document.getElementById(ELEMENT_IDS.TOGGLE_BUTTON); 
    toggleButton.addEventListener('click', (e) => {
        if (toggleButton.innerHTML == UI_STRINGS.SHOW_LETTER) {
            toggleButton.innerHTML = UI_STRINGS.SHOW_FORM;
            showClass(true, CLASS_NAMES.LETTER_CONTENT);
            showID(false, ELEMENT_IDS.FORM_CONTAINER);
        } else {
            toggleButton.innerHTML = UI_STRINGS.SHOW_LETTER;
            showClass(false, CLASS_NAMES.LETTER_CONTENT);
            showID(true, ELEMENT_IDS.FORM_CONTAINER);   
        }
    });
    debug('Letter toggle initialized');
};`,

    datePickerHelper: `function extendedDateInputs(selector = "cds--date-picker__input") {
    const elements = document.querySelectorAll(\`input.\${selector}\`);
    elements.forEach(input => {
        input.getDate = function() {
            return new Date(input.value);
        }
        input.elapsedYears = function(endDate = new Date()) {
            const startDate = this.getDate();
            const timeDiff = endDate.getTime() - startDate.getTime();
            return timeDiff / (1000 * 3600 * 24 * 365);
        }
        input.isBefore = function(date = new Date()) {
            return this.getDate() < date;
        }
        input.isAfter = function(date = new Date()) {
            return this.getDate() > date;
        }
        input.setValue = function(date = new Date()) {
            input.value = date.toLocaleDateString('en-CA');
        }
    });
}`,

    displayHelper: `
const showID = (show, id, printHideClassName = CLASS_NAMES.PRINT_HIDDEN) => {
    const element = document.getElementById(id);
    element.hidden = !show;
    element.classList.toggle(printHideClassName, !show);
};

const showClass = (show, className, printHideClassName = CLASS_NAMES.PRINT_HIDDEN) => {
    const elements = document.querySelectorAll(\`.\${className}\`); 
    elements.forEach((element) => {
        element.hidden = !show;
        element.classList.toggle(printHideClassName, !show);
    });
};

const toggleClass = (className, printHideClassName = CLASS_NAMES.PRINT_HIDDEN) => {
    document.querySelectorAll(\`.\${className}\`).forEach((element) => {
        element.hidden = !element.hidden;
        element.classList.toggle(printHideClassName);
    });
};`,

    radioHelper: ``,
    textareaHelper: ``,
    selectHelper: ``,
    checkboxHelper: ``,
    inputHelper: ``,
    textInfoHelper: ``,

    lifecycleHelper: `// Simplified bootstrap approach
(function() {
    let initialized = false;    
 // Try multiple initialization methods
    // 
    function delaySrLoop(){
       return new Promise((resolve) => {
        let srPollAttempts = 0;
        const srMaxAttempts = 50;
        const pollDelay = 200; // ms

        function poll() {
            console.log("delay loop");
            srPollAttempts++;

            let srNumberValue = document.querySelector(
                \`input[name="service-request-number-79308be9-b0f9-4b74-82c5-b52c0a721541"]\`
            )?.value || "";
            if (srPollAttempts >= srMaxAttempts || srNumberValue !== "") {
                console.log("done polling");

                resolve();
            } else {
                console.log("delaying");
                setTimeout(poll, pollDelay);
            }
        }

        poll(); // start the first check
    });

};
    async function delayInit() {
    await delaySrLoop();
    // Try immediately
    initialize();
    
    // DOM ready
    if (document.addEventListener) {
        document.addEventListener('DOMContentLoaded', initialize);
    }
    
    // Window load
    if (window.addEventListener) {
        window.addEventListener('load', initialize);
    }
    
    // Polling fallback
    let attempts = 0;
    const maxAttempts = 50;
    const pollInterval = setInterval(function() {
        attempts++;
        
        if (initialized || attempts >= maxAttempts) {
            clearInterval(pollInterval);
            if (!initialized) {
                debug('Failed to initialize after ' + maxAttempts + ' attempts');
            }
            return;
        }
        
        initialize();
    }, 200);
    return;
    }
    delayInit();
    function initialize() {
        if (initialized) return;
    
        debug('Starting initialization...');
       
        try {
            // Check if basic elements exist
            const moustacheElements = document.querySelectorAll('.moustache');
            if (moustacheElements.length === 0) {
                debug('No .moustache elements found yet...');
                return;
            }
            
            debug('Found ' + moustacheElements.length + ' .moustache elements');
            
            // Initialize template system
            initializeTemplateSystem();
            
            // Run additional initialization
            additionalInit();
            
            initialized = true;
            debug('Initialization completed successfully!');
            
        } catch (error) {
            debug('Initialization error: ' + error.message);
        }
    }
})();`
        };
    }

    /**
     * Build template function
     */
    buildTemplate(formElements, formStructure) {
        let templateString = '';
        templateString += this.templateElements.head;
        templateString += JSON.stringify(formStructure, null, 2);
        templateString += this.templateElements.body;
        templateString += this.templateElements.foot;

        // Add type-specific helpers
        for (const [key, value] of Object.entries(HAMMER_CONFIG.TYPE_HELPERS)) {
            if (HammerUtils.hasType(key, formElements)) {
                templateString += this.templateElements[value];
            }
        }
        
        templateString += this.templateElements.displayHelper;
        return templateString;
    }

    /**
     * Add custom template helper
     */
    addTemplateHelper(name, content) {
        this.templateElements[name] = content;
    }

    /**
     * Get template helper
     */
    getTemplateHelper(name) {
        return this.templateElements[name];
    }
}

/**
 * Main Hammer Processor
 */
class HammerProcessor {
    constructor() {
        this.formProcessor = new FormStructureProcessor();
        this.templateGenerator = new TemplateGenerator();
    }

    /**
     * Process JSON input and generate template
     */
    processJson(jsonString) {
        const array = HammerUtils.validateJsonInput(jsonString);
        const filename = array.formversion.form_id;
        
        console.log('Processing form:', filename);
        
        // Parse elements for form structure JSON object
        const formElements = array.formversion.elements;
        const formStructure = this.formProcessor.transformToFormStructure(formElements);
        
        // Build the template
        const templateString = this.templateGenerator.buildTemplate(formElements, formStructure);
        
        // Add script to JSON
        this.addScriptToJson(array, templateString);
        
        return array;
    }

    /**
     * Add generated script to JSON object
     */
    addScriptToJson(jsonObject, templateString) {
        // Check if scripts array exists, create if not
        if (!jsonObject.formversion.scripts) {
            jsonObject.formversion.scripts = [];
        }
        
        // Look for existing web script
        const existingWebScript = jsonObject.formversion.scripts.find(script => script.type === "web");
        
        if (existingWebScript) {
            // Concatenate with existing web script
            existingWebScript.content += "\n\n" + templateString;
        } else {
            // Create new web script entry
            const newScript = {
                type: "web",
                content: templateString
            };
            jsonObject.formversion.scripts.push(newScript);
        }
    }
}

/**
 * UI Controller
 */
class HammerUI {
    constructor() {
        this.processor = new HammerProcessor();
        this.initializeEventListeners();
    }

    /**
     * Process JSON input from UI
     */
    processJsonInput() {
        try {
            const jsonInput = document.getElementById('json-input').value;
            const processedJson = this.processor.processJson(jsonInput);
            
            // Get the generated JavaScript template
            const formElements = processedJson.formversion.elements;
            const formStructure = this.processor.formProcessor.transformToFormStructure(formElements);
            const jsTemplate = this.processor.templateGenerator.buildTemplate(formElements, formStructure);
            
            // Output the modified JSON object
            document.getElementById('json-output').value = JSON.stringify(processedJson, null, 2);
            
            // Output the JavaScript template
            document.getElementById('js-output').value = jsTemplate;
            
        } catch (error) {
            this.showError(error.message);
            console.error('Error:', error);
        }
    }

    /**
     * Copy JSON to clipboard function
     */
    copyToClipboard() {
        try {
            const output = document.getElementById('json-output');
            output.select();
            document.execCommand('copy');
            this.showSuccess('JSON copied to clipboard!');
        } catch (error) {
            this.showError('Failed to copy JSON to clipboard');
        }
    }

    /**
     * Copy JavaScript to clipboard function
     */
    copyJsToClipboard() {
        try {
            const output = document.getElementById('js-output');
            output.select();
            document.execCommand('copy');
            this.showSuccess('JavaScript copied to clipboard!');
        } catch (error) {
            this.showError('Failed to copy JavaScript to clipboard');
        }
    }

    /**
     * Download JSON as file
     */
    downloadJson() {
        try {
            const output = document.getElementById('json-output');
            const jsonContent = output.value;
            
            if (!jsonContent.trim()) {
                this.showError('No JSON content to download');
                return;
            }

            // Parse JSON to get form_id for filename
            let filename = 'hammer-output.json';
            try {
                const parsed = JSON.parse(jsonContent);
                if (parsed.formversion && parsed.formversion.form_id) {
                    filename = `${parsed.formversion.form_id}.json`;
                }
            } catch (e) {
                // Use default filename if parsing fails
            }

            this.downloadFile(jsonContent, filename, 'application/json');
            this.showSuccess(`Downloaded ${filename}`);
        } catch (error) {
            this.showError('Failed to download JSON file');
            console.error('Download error:', error);
        }
    }

    /**
     * Download JavaScript as file
     */
    downloadJs() {
        try {
            const output = document.getElementById('js-output');
            const jsContent = output.value;
            
            if (!jsContent.trim()) {
                this.showError('No JavaScript content to download');
                return;
            }

            // Get form_id for filename from JSON input
            let filename = 'hammer-template.js';
            try {
                const jsonInput = document.getElementById('json-input').value;
                const parsed = JSON.parse(jsonInput);
                if (parsed.formversion && parsed.formversion.form_id) {
                    filename = `${parsed.formversion.form_id}.js`;
                }
            } catch (e) {
                // Use default filename if parsing fails
            }

            this.downloadFile(jsContent, filename, 'application/javascript');
            this.showSuccess(`Downloaded ${filename}`);
        } catch (error) {
            this.showError('Failed to download JavaScript file');
            console.error('Download error:', error);
        }
    }

    /**
     * Generic file download helper
     */
    downloadFile(content, filename, mimeType) {
        const blob = new Blob([content], { type: mimeType });
        const url = URL.createObjectURL(blob);
        
        const a = document.createElement('a');
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
    }

    /**
     * Show error message
     */
    showError(message) {
        alert(`Error: ${message}`);
    }

    /**
     * Show success message
     */
    showSuccess(message) {
        alert(message);
    }

    /**
     * Initialize event listeners
     */
    initializeEventListeners() {
        document.addEventListener('DOMContentLoaded', () => {
            const buildButton = document.getElementById('build-template');
            const copyButton = document.getElementById('copy-to-clipboard');
            const downloadButton = document.getElementById('download-json');
            const copyJsButton = document.getElementById('copy-js-to-clipboard');
            const downloadJsButton = document.getElementById('download-js');
            
            if (buildButton) {
                buildButton.addEventListener('click', () => this.processJsonInput());
            }
            
            if (copyButton) {
                copyButton.addEventListener('click', () => this.copyToClipboard());
            }
            
            if (downloadButton) {
                downloadButton.addEventListener('click', () => this.downloadJson());
            }
            
            if (copyJsButton) {
                copyJsButton.addEventListener('click', () => this.copyJsToClipboard());
            }
            
            if (downloadJsButton) {
                downloadJsButton.addEventListener('click', () => this.downloadJs());
            }
        });
    }
}

// Initialize the application
const hammerApp = new HammerUI();

// HTML Template Generator
class HTMLTemplateGenerator {
    constructor() {
        this.templates = {
    SDPRCorrespondence: `
    `,
    MCFDCorrespondence : `
    `,
        };
    }
}

// CSS Template Generator
class CSSTemplateGenerator {
    constructor() {
        this.templates = {
    SDPRCorrespondence: `
    `,
    MCFDCorrespondence : `
    `,
        };
    }
}


    </script>
    <h1>Hammer</h1>
<div class="text-areas">
    <div id="json-input-container">
        <label for="json-input">JSON Input</label>
        <textarea name="json-input" id="json-input" class="json-box" rows="20"></textarea> <br>
        <button id="build-template">Forge Template</button>
   </div>

   <div id="json-outout-container">
    <label for="json-output">JSON Output</label>
    <textarea name="json-output" id="json-output" class="json-box" rows="20"></textarea><br>
    <button id="copy-to-clipboard">Copy to Clipboard</button>
    <button id="download-json">Download JSON</button>
   </div>

   <div id="js-output-container">
    <label for="js-output">JavaScript Output</label>
    <textarea name="js-output" id="js-output" class="json-box" rows="20"></textarea><br>
    <button id="copy-js-to-clipboard">Copy to Clipboard</button>
    <button id="download-js">Download JavaScript</button>
   </div>
</div>
   
<div class="container">
    

    <p>Hammer is a tool for forging JSON templates from form data.</p>

    <p>After creating the form JSON using Klamm to build out the form elements, you can use Hammer to generate a template for the JavaScript</p>

    <h2>What is Hammer doing?</h2>

    <ol>
        <lh>Hammer parses the form JSON and does the following:</lh>
        <li>Generates a data-structure for the form elements using the UUIDs</li>
        <li>Adds common form classes and strings</li>
        <li>Adds helper scripts for form elements that appear in the form</li>
        <li>Adds an init function for the form</li>
        <li>Adds a render function for the form</li>
        <li>Adds a event listener function for the form</li>
        <li>Adds this script to the form JSON</li>
        <li>Outputs the JSON to the output area</li>
    </ol>

    <h2>HTML & CSS Templates</h2>

    <p>Hammer also generates HTML templates for common patterns.</p>

    <h3>SDPR Correspondence</h3>
    <p>SDPR Correspondence is a template for letters to clients from Social Development and Poverty Reduction.</p>

    <ul>
        <lh>It includes:</lh>
        <li>Letter Header</li>
        <li>Letter Body</li>
        <li>Letter Footer</li>
        <li>Moustache variables for common strings.</li>
    </ul>

    <h3>MCFD Correspondence</h3>
    <p>MCFD Correspondence is a template for letters to clients from the Ministry of Children and Family Development.</p>

    <ul>
        <lh>It includes:</lh>
        <li>Letter Header</li>
        <li>Letter Body</li>
        <li>Letter Footer</li>
        <li>Moustache variables for common strings.</li>
    </ul>    
</div>
 

</body>
</html>

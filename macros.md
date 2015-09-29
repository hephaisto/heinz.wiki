Macros are scripts that are not tied to a specific endpoint.
They are represented as simple buttons in the web interface, which execute the attached python script.
Complicated actions should be implemented by calling a function that was defined in a [[script|scripts]].

# Example

    macros
    {
        "switch off everything" "switch_off_everything()"
    }

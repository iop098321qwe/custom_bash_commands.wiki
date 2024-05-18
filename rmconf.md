```bash
################################################################################
# Remove cbc configuration file
################################################################################

# Function to remove configuration file for CBC
function rmconf() {
    if [ -f "$CONFIG_FILE" ]; then
        rm "$CONFIG_FILE"
        echo "Config file removed."
    else
        echo "Config file does not exist."
    fi
}
```
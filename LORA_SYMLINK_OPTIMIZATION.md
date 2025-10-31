# LoRA Symlink Performance Optimization

## Problem

When using symlinks in the LoRA folder pointing to network paths with many files, ComfyUI performs a full recursive scan of all directories before executing workflows. This causes workflows that normally take 5-10 seconds to take 11+ minutes.

## Solution

This patch adds support for `.comfy_skip_scan` marker files that tell ComfyUI to skip recursive scanning of specific directories while still allowing direct file access via the API.

## How It Works

1. **Directory Scanning**: When ComfyUI scans for models, it checks for a `.comfy_skip_scan` file in each directory
2. **Skip Behavior**: If found, that directory is not recursively scanned
3. **Direct Access**: Files in skipped directories can still be accessed directly by providing their full path
4. **Cache Optimization**: Directories with the skip marker don't trigger cache invalidation based on modification time

## Usage Instructions

### Step 1: Identify the directory to skip

In your case, you have a symlink structure like:
```
models/loras/symlink -> /network/path/with/many/loras
```

### Step 2: Create the skip marker file

Navigate to the symlink directory and create an empty `.comfy_skip_scan` file:

```bash
# Option A: If the symlink itself should be skipped
touch models/loras/symlink/.comfy_skip_scan

# Option B: If you have multiple subdirectories and want to skip specific ones
touch models/loras/symlink/SDXL/.comfy_skip_scan
```

### Step 3: Use direct paths in your API workflows

When using the API, provide the full relative path to the LoRA file:

```json
{
  "inputs": {
    "lora_name": "symlink/SDXL/dashboard_view.safetensors",
    "strength_model": 1.0,
    "strength_clip": 1.0,
    "model": ["4", 0],
    "clip": ["4", 1]
  },
  "class_type": "LoraLoader"
}
```

### Step 4: Restart ComfyUI

After creating the `.comfy_skip_scan` file, restart ComfyUI for the changes to take effect.

## Benefits

- **Instant Workflow Execution**: Workflows will run immediately without waiting for directory scanning
- **Network-Friendly**: Prevents excessive network I/O on mounted/symlinked network paths
- **API-Optimized**: Perfect for API usage where you specify exact file paths
- **Backward Compatible**: Doesn't affect existing workflows or frontend functionality
- **Selective**: You can choose which directories to skip scanning

## Important Notes

1. **Frontend Limitation**: The frontend dropdown list will not show files from skipped directories. This optimization is intended for API usage where you specify exact paths.

2. **File Access**: As long as you provide the correct path, ComfyUI will still load the file. The `get_full_path()` function checks for file existence directly without needing the full list.

3. **Multiple Markers**: You can create multiple `.comfy_skip_scan` files in different subdirectories to have fine-grained control over what gets scanned.

4. **Removal**: To restore full scanning behavior, simply delete the `.comfy_skip_scan` file and restart ComfyUI.

## Example Directory Structure

```
models/loras/
├── local_lora_1.safetensors          # Will be scanned
├── local_lora_2.safetensors          # Will be scanned
├── subfolder/                         # Will be scanned
│   └── local_lora_3.safetensors
└── symlink/                           # Symlink to network path
    ├── .comfy_skip_scan              # Skip marker - prevents scanning
    ├── SDXL/
    │   ├── lora_1.safetensors        # Not listed, but accessible via path
    │   ├── lora_2.safetensors
    │   └── ... (thousands more)
    └── SD15/
        └── ... (thousands more)
```

## Technical Details

The patch modifies two functions in `folder_paths.py`:

1. **`recursive_search()`**: Checks for `.comfy_skip_scan` marker and skips directories that have it
2. **`cached_filename_list_()`**: Skips modification time checks for directories with the marker, preventing unnecessary cache invalidation

This ensures that:
- Large network directories don't slow down ComfyUI startup or workflow execution
- Direct file access still works perfectly
- Cache remains stable for skipped directories

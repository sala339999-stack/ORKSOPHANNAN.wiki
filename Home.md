Welcome to the ORKSOPHANNAN wiki!
{
  "title": "Code scanning AI Scan organization settings",
  "description": "The AI Scan organization setting",
  "type": "object",
  "properties": {
    "pr_scan": {
      "description": "Whether AI Scan on pull requests is enabled for the organization. The organization setting respects enterprise policy, and repositories inherit it: when disabled, repositories cannot enable AI Scan; when enabled, repositories can still opt out.",
      "type": "string",
      "enum": [
        "enabled",
        "disabled"
      ]
    },
    "repository_scan": {
      "description": "Whether the full repository AI Scan is enabled for the organization. The organization setting respects enterprise policy, and repositories inherit it: when disabled, repositories cannot enable the full repository AI Scan; when enabled, repositories can still opt out.",
      "type": "string",
      "enum": [
        "enabled",
        "disabled"
      ]
    }
  },
  "required": [
    "pr_scan"
  ]
}
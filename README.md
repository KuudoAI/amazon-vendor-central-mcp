# Amazon Vendor Central MCP server (Amazon Vendor Central MCP) by Kuudo

Purchase orders, direct fulfillment, shipments, invoices, reports, and vendor operations, built directly on the official Selling Partner API.

[![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-8A2BE2?style=flat-square)](https://modelcontextprotocol.io/) [![Registry](https://img.shields.io/badge/MCP%20Registry-io.github.KuudoAI%2Famazon--vendor--central--mcp-blue?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.KuudoAI%2Famazon-vendor-central-mcp&version=latest) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE) [![Community](https://img.shields.io/badge/Kuudo-community-D97757?style=flat-square)](https://github.com/KuudoAI/community)

Product page: https://www.kuudo.com/features/amazon-vendor-central-mcp/ · Docs: https://www.kuudo.com/docs/mcp-reference/tools/ · Pricing: https://www.kuudo.com/pricing.md

## Connect

### Managed MCP

Add `https://sp.kuudo.com/mcp` as a remote HTTP server in your AI client. Approve Kuudo sign-in in the browser and choose the intended organization.
Seller Central and Vendor Central share this URL. Authorize the intended Vendor Central account separately and verify the account and marketplace with a read-only request.

[Connection steps](https://www.kuudo.com/docs/managed-mcp/vendor-central/) · [Choose a workflow](https://www.kuudo.com/agents.md)


Community uses [Managed MCP](https://www.kuudo.com/docs/managed-mcp/). Pro supports Managed MCP or Private Cloud.

### Private Cloud

Use the connection details from your Kuudo dashboard.

```json
{
  "mcpServers": {
    "amazon-vendor-central-mcp": {
      "url": "https://<your-host>/mcp",
      "headers": {
        "Authorization": "Bearer <your Kuudo API key>"
      }
    }
  }
}
```

Replace `<your-host>` with the hostname of your deployment and the bearer value with your Kuudo API key.

## What this repository is

This repository holds registry metadata and a catalog-only stub. Live execution runs in your Kuudo deployment. The server source is not published. The stub in `src/` answers `tools/list` with the catalog below, serves the same catalog as one resource (`kuudo://catalog/tools.json`), offers one prompt (`connect`) carrying the setup guidance, and returns an error with that guidance on any call, so registries and clients can inspect the surface without any access to Amazon.

### Inspect the catalog locally with Docker

The image runs the same catalog-only stub over stdio. It is not the live server.

```bash
docker build -t amazon-vendor-central-mcp .
docker run -i --rm amazon-vendor-central-mcp
```

Point a client at it with a stdio entry:

```json
{
  "mcpServers": {
    "amazon-vendor-central-mcp-catalog": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "amazon-vendor-central-mcp"]
    }
  }
}
```

## Tools

42 API operations exposed as 42 tools across 13 Selling Partner API resources. This catalog lists the Vendor-prefixed Selling Partner API resources. Vendor Retail Analytics, Data Kiosk, and A+ Content reach vendor data through shared Selling Partner resources your deployment also exposes. The production server's built-in setup and status tools are not listed here.

Argument schemas are not published in this catalog: every tool carries an empty object schema, and the live server in your deployment validates the real parameters on each call.

| Resource | Operations |
| --- | ---: |
| VendorDFI | 1 |
| VendorDirectFulfillmentOrders20211228 | 3 |
| VendorDirectFulfillmentOrdersV1 | 3 |
| VendorDirectFulfillmentPaymentsV1 | 1 |
| VendorDirectFulfillmentSandboxData | 2 |
| VendorDirectFulfillmentShipping20211228 | 11 |
| VendorDirectFulfillmentShippingV1 | 9 |
| VendorDirectFulfillmentTransactions20211228 | 1 |
| VendorDirectFulfillmentTransactionsV1 | 1 |
| VendorInvoicesV1 | 1 |
| VendorOrdersV1 | 4 |
| VendorShipmentsV1 | 4 |
| VendorTransactionStatusV1 | 1 |

<details>
<summary>Every operation (42)</summary>

| Tool | Access | What it does |
| --- | --- | --- |
| `dfi_submitInventoryUpdate` | write | Submits inventory updates for the specified warehouse for either a partial or full feed of inventory items. |
| `vendor-direct-fulfillment-orders-2021-12-28_submitAcknowledgement` | write | Submits acknowledgements for one or more purchase orders. |
| `vendor-direct-fulfillment-orders-2021-12-28_getOrders` | read | Returns a list of purchase orders created during the time frame that you specify. |
| `vendor-direct-fulfillment-orders-2021-12-28_getOrder` | read | Returns purchase order information for the purchaseOrderNumber that you specify. |
| `dfo_submitAcknowledgement` | write | Submits acknowledgements for one or more purchase orders. |
| `dfo_getOrders` | read | Returns a list of purchase orders created during the time frame that you specify. |
| `dfo_getOrder` | read | Returns purchase order information for the purchaseOrderNumber that you specify. |
| `dfp_submitInvoice` | write | Submits one or more invoices for a vendor's direct fulfillment orders. |
| `vendor-direct-fulfillment-sandbox_generateOrderScenarios` | write | Submits a request to generate test order data for Vendor Direct Fulfillment API entities. |
| `vendor-direct-fulfillment-sandbox_getOrderScenarios` | read | Returns the status of the transaction indicated by the specified transactionId. |
| `vendor-direct-fulfillment-shipping-2021-12-28_createContainerLabel` | write | Creates a container (pallet) label for the associated shipment package. |
| `vendor-direct-fulfillment-shipping-2021-12-28_getCustomerInvoices` | read | Returns a list of customer invoices created during a time frame that you specify. |
| `vendor-direct-fulfillment-shipping-2021-12-28_getCustomerInvoice` | read | Returns a customer invoice based on the purchaseOrderNumber that you specify. |
| `vendor-direct-fulfillment-shipping-2021-12-28_getPackingSlips` | read | Returns a list of packing slips for the purchase orders that match the criteria specified. |
| `vendor-direct-fulfillment-shipping-2021-12-28_getPackingSlip` | read | Returns a packing slip based on the purchaseOrderNumber that you specify. |
| `vendor-direct-fulfillment-shipping-2021-12-28_submitShipmentConfirmations` | write | Submits one or more shipment confirmations for vendor orders. |
| `vendor-direct-fulfillment-shipping-2021-12-28_submitShipmentStatusUpdates` | write | This operation is only to be used by Vendor-Own-Carrier (VOC) vendors. |
| `vendor-direct-fulfillment-shipping-2021-12-28_getShippingLabels` | read | Returns a list of shipping labels created during the time frame that you specify. |
| `vendor-direct-fulfillment-shipping-2021-12-28_submitShippingLabelRequest` | write | Creates a shipping label for a purchase order and returns a transactionId for reference. |
| `vendor-direct-fulfillment-shipping-2021-12-28_getShippingLabel` | read | Returns a shipping label for the purchaseOrderNumber that you specify. |
| `vendor-direct-fulfillment-shipping-2021-12-28_createShippingLabels` | write | Creates shipping labels for a purchase order and returns the labels. |
| `dfs_getCustomerInvoices` | read | Returns a list of customer invoices created during a time frame that you specify. |
| `dfs_getCustomerInvoice` | read | Returns a customer invoice based on the purchaseOrderNumber that you specify. |
| `dfs_getPackingSlips` | read | Returns a list of packing slips for the purchase orders that match the criteria specified. |
| `dfs_getPackingSlip` | read | Returns a packing slip based on the purchaseOrderNumber that you specify. |
| `dfs_submitShipmentConfirmations` | write | Submits one or more shipment confirmations for vendor orders. |
| `dfs_submitShipmentStatusUpdates` | write | This API call is only to be used by Vendor-Own-Carrier (VOC) vendors. |
| `dfs_getShippingLabels` | read | Returns a list of shipping labels created during the time frame that you specify. |
| `dfs_submitShippingLabelRequest` | write | Creates a shipping label for a purchase order and returns a transactionId for reference. |
| `dfs_getShippingLabel` | read | Returns a shipping label for the purchaseOrderNumber that you specify. |
| `vendor-direct-fulfillment-transactions-2021-12-28_getTransactionStatus` | read | Returns the status of the transaction indicated by the specified transactionId. |
| `dft_getTransactionStatus` | read | Returns the status of the transaction indicated by the specified transactionId. |
| `vinv_submitInvoices` | write | Submit new invoices to Amazon. |
| `vpo_submitAcknowledgement` | write | Submits acknowledgements for one or more purchase orders. |
| `vpo_getPurchaseOrders` | read | Returns a list of purchase orders created or changed during the time frame that you specify. |
| `vpo_getPurchaseOrder` | read | Returns a purchase order based on the purchaseOrderNumber value that you specify. |
| `vpo_getPurchaseOrdersStatus` | read | Returns purchase order statuses based on the filters that you specify. |
| `vshp_SubmitShipmentConfirmations` | write | Submits one or more shipment confirmations for vendor orders. |
| `vshp_GetShipmentDetails` | read | Returns the Details about Shipment, Carrier Details, status of the shipment, container details and other details related to shipment based on the filter parameters value that you specify. |
| `vshp_SubmitShipments` | write | Submits one or more shipment request for vendor Orders. |
| `vshp_GetShipmentLabels` | read | Returns small parcel shipment labels based on the filters that you specify. |
| `vts_getTransaction` | read | Returns the status of the transaction that you specify. |

</details>

## Set up your client
- [Activepieces Run Agent: Connect a Private MCP Server](https://www.kuudo.com/docs/quick-start/activepieces/)
- [Google Antigravity MCP Setup for Amazon Accounts](https://www.kuudo.com/docs/quick-start/antigravity/)
- [ChatGPT Skills: Create, Test and Share a Workflow](https://www.kuudo.com/docs/quick-start/chatgpt-skills/)
- [Connect Your Amazon Accounts to ChatGPT](https://www.kuudo.com/docs/quick-start/chatgpt/)
- [Connect Your Amazon Accounts to Claude](https://www.kuudo.com/docs/quick-start/claude-ai/)
- [How to Use Claude Skills on the Web and Desktop](https://www.kuudo.com/docs/quick-start/claude-app-skills/)
- [Claude Code MCP for Amazon Seller, Vendor and Ads](https://www.kuudo.com/docs/quick-start/claude-code-mcp/)
- [Connect Claude Cowork to Amazon Ads and Seller Data](https://www.kuudo.com/docs/quick-start/claude-cowork-amazon/)
- [Create and Install Claude Code Skills](https://www.kuudo.com/docs/quick-start/claude-skills/)
- [Install Codex Skills for a Project or User](https://www.kuudo.com/docs/quick-start/codex-skills/)
- [Codex MCP Setup for Amazon Data in the CLI and IDE](https://www.kuudo.com/docs/quick-start/codex/)
- [Cursor MCP Setup for Amazon Tools in mcp.json](https://www.kuudo.com/docs/quick-start/cursor/)
- [Grok Bot MCP Setup for Kuudo](https://www.kuudo.com/docs/quick-start/grok-bot/)
- [Hermes Agent MCP Setup for a Private Server](https://www.kuudo.com/docs/quick-start/hermes/)
- [How to Connect Amazon Ads to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-ads-to-chatgpt/)
- [How to Connect Amazon Ads to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-ads-to-claude/)
- [How to Connect Amazon Seller Central to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-seller-central-to-chatgpt/)
- [How to Connect Amazon Seller Central to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-seller-central-to-claude/)
- [How to Connect Amazon Vendor Central to ChatGPT](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-vendor-central-to-chatgpt/)
- [How to Connect Amazon Vendor Central to Claude](https://www.kuudo.com/docs/quick-start/how-to-connect-amazon-vendor-central-to-claude/)
- [Lovable MCP Setup for Amazon Data](https://www.kuudo.com/docs/quick-start/lovable/)
- [Meta Muse MCP Setup for Kuudo](https://www.kuudo.com/docs/quick-start/meta-muse/)
- [n8n MCP Client Tool Setup for Amazon Ads](https://www.kuudo.com/docs/quick-start/n8n/)
- [Connect NanoClaw to a Private MCP Server](https://www.kuudo.com/docs/quick-start/nanoclaw/)
- [Connect the OpenAI Responses API to Amazon MCP](https://www.kuudo.com/docs/quick-start/openai-api/)
- [OpenClaw MCP Setup for a Private Amazon Server](https://www.kuudo.com/docs/quick-start/openclaw/)
- [Connect Perplexity MCP to Amazon Accounts](https://www.kuudo.com/docs/quick-start/perplexity/)

## Playbooks

Operator guides grounded in Amazon's own documentation, each with the artifact the agent produces:
- [Build an Amazon Retail Dashboard in Claude](https://www.kuudo.com/guides/amazon-retail-dashboard-in-claude/)
- [Amazon Vendor Central Catalog: Find Data Gaps](https://www.kuudo.com/guides/vendor-ara-catalog-quality/)
- [Amazon Shortage Claims: Reconcile and Dispute](https://www.kuudo.com/guides/amazon-shortage-claims/)
- [Amazon Direct Fulfillment: From Order to Shipment](https://www.kuudo.com/guides/amazon-direct-fulfillment/)
- [Amazon Vendor Central EDI: Set It Up or Use the API](https://www.kuudo.com/guides/amazon-vendor-central-edi/)
- [Amazon Retail Analytics API: ARA to Your Warehouse](https://www.kuudo.com/guides/vendor-retail-analytics-api-warehouse/)
- [How to Prevent Amazon Vendor Chargebacks](https://www.kuudo.com/guides/vendor-operational-performance-chargebacks/)
- [Vendor Central vs Seller Central for Hybrid Brands](https://www.kuudo.com/guides/vendor-central-vs-seller-central/)
- [Amazon Glance Views and Conversion Rate Explained](https://www.kuudo.com/guides/vendor-ara-traffic-dashboard/)
- [Amazon P70 Forecast: Build a Vendor Production Plan](https://www.kuudo.com/guides/vendor-ara-demand-forecast/)
- [Amazon Vendor Inventory Health: Rank by Cost](https://www.kuudo.com/guides/vendor-ara-inventory-health/)
- [Amazon Retail Analytics Sales: Compare Views](https://www.kuudo.com/guides/vendor-ara-sales-dashboard/)
- [Amazon A+ Content Rejected: Triage the Cause](https://www.kuudo.com/guides/vendor-aplus-error-resolution/)
- [Amazon A+ Content Automation: Preflight and Patch](https://www.kuudo.com/guides/vendor-aplus-content-automation/)
- [Automate Amazon Vendor Listing Quality Checks](https://www.kuudo.com/guides/vendor-listing-quality-automation/)
- [Fix an Amazon A+ Content ASIN Error Before Writing](https://www.kuudo.com/guides/vendor-catalog-data-preflight/)
- [Amazon Retail Analytics Metrics and Report Types](https://www.kuudo.com/guides/vendor-ara-reports-metric-glossary/)
- [Amazon Net PPM Analysis: Find ASIN Margin Leakage](https://www.kuudo.com/guides/vendor-net-ppm-margin-leakage/)
- [Dispute Amazon PO On-Time Accuracy Chargebacks](https://www.kuudo.com/guides/vendor-po-chargeback-disputes/)

## How it compares
- [Agent Central Alternative for Amazon MCP](https://www.kuudo.com/compare/kuudo-vs-agentcentral/)

## Reads, writes, approvals

Read tools are safe to call freely. Write tools are guarded and can require approval before anything changes on Amazon. The full read-versus-write split is documented at https://www.kuudo.com/docs/mcp-reference/tools/.

## Kuudo

- Website: https://www.kuudo.com/
- Docs: https://www.kuudo.com/docs/
- Guides: https://www.kuudo.com/guides/
- Community, bugs, and questions: https://github.com/KuudoAI/community
- Roadmap: https://github.com/orgs/KuudoAI/projects
- Machine-readable: https://www.kuudo.com/llms.txt · https://www.kuudo.com/pricing.md

Generated from KuudoAI/marketing. Do not edit by hand; changes are overwritten on the next sync.

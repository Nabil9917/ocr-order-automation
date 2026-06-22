# Challenge 2 – PDF OCR Approval Workflow

## OCR Used

**Mistral AI OCR (Cloud OCR)**

The workflow uses Mistral AI OCR to extract text and tables from PDF documents.

---

## Included Files

* `workflow.json` – Exported n8n workflow
* `docker-compose.yml` – Optional Docker setup
* `README.md` – Installation and execution guide
* `Accuracy Table.docx` – Field-level accuracy results
* `test_files/lookup.csv` – SKU lookup file
* `test_files/test_pdf_1_standard.pdf`
* `test_files/test_pdf_2_lookup_matches.pdf`
* `test_files/test_pdf_3_mixed.pdf`
* `test_files/test_pdf_4_extra_text_reordered.pdf`
* `test_files/test_pdf_5_many_items.pdf`

---

## Installation

### Requirements

* Docker
* n8n
* ngrok
* Mistral AI API Key

### Why ngrok is used

The workflow uses multiple webhooks (Upload Page, PDF Upload, and Approval Page).

Since n8n runs locally inside a Docker container, these webhooks are not publicly accessible by default. ngrok creates a secure public HTTPS URL that forwards requests to the local n8n instance.

This allows the complete workflow, including the approval page, to be accessed through a browser using public webhook URLs.

### Install ngrok

Download ngrok from:

https://ngrok.com/download

After installation, start ngrok:

```bash
ngrok http 5678
```

Copy the generated HTTPS URL and use it when starting n8n and configuring the webhook URLs inside the workflow.

### Start n8n

```bash
docker run -it --name n8n \
-p 5678:5678 \
-e WEBHOOK_URL=https://YOUR_NGROK_URL \
-e N8N_HOST=YOUR_NGROK_HOST \
-e N8N_PROTOCOL=https \
-e N8N_EDITOR_BASE_URL=https://YOUR_NGROK_URL \
n8nio/n8n
```

Alternatively, the included `docker-compose.yml` file can be used.

If a new ngrok URL is generated, update the webhook URLs inside the workflow accordingly.

---

## Configure Mistral OCR

1. Create a Mistral AI account.
2. Generate an API key.
3. In n8n, create a **Header Auth** credential.
4. Add the following header:

```text
Authorization: Bearer YOUR_MISTRAL_API_KEY
```

5. Assign the credential to all Mistral OCR HTTP Request nodes.

Optional video guide:

https://youtu.be/85qo6qC4r-0?si=bBjwcULcOvkpGTKx

---

## CSV Lookup File

Create the required directory inside the container:

```bash
docker exec n8n mkdir -p /home/node/.n8n-files
```

Copy the lookup file into the container:

```bash
docker cp YOUR_FILE_PATH/lookup.csv n8n:/home/node/.n8n-files/lookup.csv
```

Example:

```bash
docker cp test_files/lookup.csv n8n:/home/node/.n8n-files/lookup.csv
```

---

## Run Steps

1. Start ngrok.
2. Start n8n using the ngrok URL.
3. Import `workflow.json` into n8n.
4. Configure the Mistral OCR credentials.
5. Copy `lookup.csv` into the container.
6. Open each Webhook node and copy its **Production URL** (not the Test URL).
7. Update the URLs inside:

   * **Respond to Webhook** node (Upload Page workflow)
   * **Create Approval Page** node
8. Replace the existing URLs with the corresponding Production URLs.
9. Click **Publish** to activate the workflow.
10. Open the Upload Page using its Production URL.
11. Upload a PDF document.
12. Review the extracted data on the approval page.
13. Approve or reject the request.
14. Receive the final JSON output.

---

## Important

* Use the **Production URL**, not the **Test URL**.
* The workflow must be **Published** before testing.
* Test URLs only work while n8n is listening for a test execution.
* Production URLs work continuously after the workflow is published.
* The webhook URLs referenced in the **Respond to Webhook** node and the **Create Approval Page** node must match the Production URLs of the corresponding Webhook nodes.

---

## Test Steps

1. Open the Upload Page.
2. Upload a PDF from the `test_files` directory.
3. Verify that the required fields are extracted correctly:

   * customer
   * order_id
   * delivery_date
   * items
4. Verify that SKUs starting with **"1"** are matched against `lookup.csv`.
5. Verify that matching SKUs receive the correct:

   * weight
   * unit
6. Enter an approver email address.
7. Approve the request.
8. Verify that the final JSON contains:

   * customer
   * order_id
   * delivery_date
   * items
   * approved_by
   * approved_at

The workflow was successfully tested using the five PDF files provided in the `test_files` directory.

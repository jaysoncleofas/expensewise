# Receipt Attachment with OCR Auto-Fill Feature

## Overview
This feature allows users to attach receipts directly when creating or editing transactions. The system uses OCR (Optical Character Recognition) to automatically extract data from the receipt and pre-fill the transaction form.

## User Experience

### How to Use
1. Click **"+ Add Transaction"** on the Transactions page
2. Fill in basic transaction details (Type, Wallet, etc.)
3. Scroll down to the **"📎 Attach Receipt (Optional)"** section
4. Click **"📷 Choose File"** and select a receipt image (JPG, PNG, GIF) or PDF
5. Wait a few seconds for OCR processing
6. The form automatically fills with detected data:
   - **Amount**: Extracts dollar amounts from receipt
   - **Description**: Uses the first meaningful line from the receipt
   - **Notes**: Contains the full OCR-extracted text
7. Review and adjust the auto-filled data as needed
8. Click **"Create"** to save the transaction with the attached receipt

### Features
- ✅ **Smart OCR Detection**: Automatically extracts amount, description, and notes
- 📝 **Multiple Formats**: Supports JPG, PNG, GIF, and PDF files
- 📏 **File Validation**: Checks file type and size (max 10MB)
- 🔍 **OCR Preview**: Shows what data was detected from the receipt
- 🔄 **Auto-Fill**: Only fills empty fields, won't overwrite your data
- 🗑️ **Receipt Removal**: Option to remove attached receipt before saving
- 🔗 **Automatic Linking**: Receipt is linked to transaction when saved

## Technical Implementation

### Backend Changes

#### 1. Modified Receipt Upload Endpoint
**File**: `backend/routers/receipts.py`

**Changes**:
```python
# Made transaction_id optional
@router.post("", status_code=status.HTTP_201_CREATED)
async def upload_receipt(
    file: UploadFile = File(...),
    transaction_id: Optional[int] = None,  # Now optional
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db)
):
```

**Benefits**:
- Receipts can be uploaded before transaction is created
- Allows for receipt upload during transaction creation flow

#### 2. OCR Text Parsing Function
**File**: `backend/routers/receipts.py`

**New Function**: `parse_ocr_text(ocr_text: str) -> dict`

**Capabilities**:
- **Amount Detection**: Uses regex patterns to find:
  - Dollar amounts: `$123.45`, `$1,234.56`
  - Plain amounts: `123.45 USD`
  - Labeled amounts: `Total: $123.45`, `Amount: 50.00`
- **Description Extraction**: Finds first meaningful line (3-100 chars, not pure numbers)
- **Notes**: Returns full OCR text

**Patterns**:
```python
amount_patterns = [
    r'\$\s*(\d+(?:,\d{3})*(?:\.\d{2})?)',  # $123.45, $1,234.56
    r'(\d+(?:,\d{3})*\.\d{2})\s*(?:USD|usd|\$)?',  # 123.45 USD
    r'(?:Total|TOTAL|Amount|AMOUNT|Pay|PAY)[\s:]*\$?\s*(\d+(?:,\d{3})*(?:\.\d{2})?)',
]
```

#### 3. New Response Format
**Returns**:
```json
{
  "id": 1,
  "transaction_id": null,
  "filename": "uuid.jpg",
  "original_filename": "receipt.jpg",
  "file_type": "image/jpeg",
  "file_size": 123456,
  "ocr_text": "Full extracted text...",
  "parsed_data": {
    "amount": 45.99,
    "description": "Coffee Shop Receipt",
    "notes": "Full extracted text..."
  },
  "uploaded_at": "2025-10-26T..."
}
```

#### 4. New Endpoint: Link Receipt to Transaction
**Endpoint**: `PUT /api/receipts/{receipt_id}/link-transaction`

**Purpose**: Links an orphaned receipt to a transaction after transaction is created

**Parameters**:
- `receipt_id`: ID of the receipt to link
- `transaction_id`: ID of the transaction (query parameter)

**Usage**: Called automatically by frontend after transaction creation

### Frontend Changes

#### 1. New UI Components
**File**: `frontend/pages/transactions.vue`

**Added**:
- Receipt attachment section in transaction modal
- File input (hidden, triggered by button)
- Upload progress indicator
- Receipt preview with OCR data display
- Remove receipt button

#### 2. New State Variables
```typescript
const attachedReceipt = ref<any>(null)
const uploadingReceipt = ref(false)
const receiptFileInput = ref<HTMLInputElement | null>(null)
```

#### 3. Upload Handler
**Function**: `handleReceiptUpload(event: Event)`

**Flow**:
1. Validates file type and size
2. Creates FormData with file
3. Uploads to `/api/receipts` (no transaction_id)
4. Stores response in `attachedReceipt`
5. Auto-fills form fields from `parsed_data`:
   - Only fills if field is currently empty
   - Shows alert when data is auto-filled
6. Clears file input

#### 4. Save Handler Enhancement
**Function**: `handleSaveTransaction()`

**Added Logic**:
```typescript
// After transaction is created/updated
if (attachedReceipt.value && attachedReceipt.value.id) {
  await $api.put(`/receipts/${attachedReceipt.value.id}/link-transaction`, null, {
    params: { transaction_id: transactionId }
  })
}
```

#### 5. Receipt Removal
**Function**: `removeAttachedReceipt()`

**Behavior**:
- Confirms with user
- Deletes receipt from server
- Clears `attachedReceipt` state

## OCR Configuration

### Requirements
- **Python Package**: `pytesseract` (Python wrapper)
- **System Binary**: `tesseract` (OCR engine)
- **Image Processing**: `Pillow` (PIL)

### Installation Status
✅ Already installed via previous migration:
```bash
pip install pytesseract pillow
brew install tesseract  # macOS
```

### OCR Status Check
The backend automatically detects OCR availability:
```python
OCR_ENABLED = False
try:
    import pytesseract
    from PIL import Image
    OCR_ENABLED = True
except ImportError:
    print("Warning: OCR disabled")
```

## User Workflow Examples

### Example 1: New Transaction with Receipt
```
1. User clicks "+ Add Transaction"
2. Selects "Expense" type and "Groceries" wallet
3. Clicks "📷 Choose File" in receipt section
4. Selects receipt image from phone/computer
5. System processes OCR (2-3 seconds)
6. Form auto-fills:
   - Amount: 87.45
   - Description: "Whole Foods Market"
   - Notes: "WHOLE FOODS MARKET\n123 Main St\nTotal: $87.45\nDate: 10/26/2025"
7. User reviews and adjusts category to "Food"
8. Clicks "Create"
9. Transaction saved with receipt linked
```

### Example 2: Editing Existing Transaction
```
1. User edits transaction that already has data
2. Attaches receipt with amount $50.00
3. Since amount field already has $45.00, it's NOT overwritten
4. Description field is empty, so it gets auto-filled
5. User has full control over which fields to keep
```

## Error Handling

### File Validation
- **Invalid Type**: Alert shown, file rejected
- **Too Large (>10MB)**: Alert shown, file rejected
- **Upload Failure**: Error message displayed, no partial state

### OCR Failures
- **OCR Not Available**: Receipt still uploaded, no auto-fill
- **No Text Detected**: Receipt uploaded, empty parsed_data
- **Parsing Errors**: Gracefully handled, partial data used

### Transaction Linking
- **Link Fails**: Transaction still created, receipt remains orphaned
- **No Receipt**: Transaction works normally (receipt is optional)

## Database Schema

### No Schema Changes Required
Uses existing `receipts` table with `transaction_id` as nullable:
```sql
CREATE TABLE receipts (
  id INT PRIMARY KEY AUTO_INCREMENT,
  transaction_id INT NULL,  -- Can be null initially
  user_id INT NOT NULL,
  filename VARCHAR(255) NOT NULL,
  original_filename VARCHAR(255) NOT NULL,
  file_path VARCHAR(500) NOT NULL,
  file_type VARCHAR(100) NOT NULL,
  file_size INT NOT NULL,
  ocr_text TEXT NULL,
  uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (transaction_id) REFERENCES transactions(id) ON DELETE CASCADE,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

## API Endpoints

### 1. Upload Receipt (Modified)
```
POST /api/receipts
Content-Type: multipart/form-data

Body:
  - file: File (required)
  - transaction_id: int (optional)

Response: 201 Created
{
  "id": 1,
  "transaction_id": null,
  "filename": "uuid.jpg",
  "original_filename": "receipt.jpg",
  "parsed_data": {
    "amount": 45.99,
    "description": "Coffee Shop",
    "notes": "..."
  }
}
```

### 2. Link Receipt to Transaction (New)
```
PUT /api/receipts/{receipt_id}/link-transaction?transaction_id={transaction_id}

Response: 200 OK
{
  "id": 1,
  "transaction_id": 123,
  "message": "Receipt linked to transaction successfully"
}
```

## Testing

### Manual Testing Steps
1. **Basic Upload**:
   - Create transaction with receipt
   - Verify receipt appears in transaction receipts modal
   - Verify OCR extracted correct data

2. **Auto-Fill Testing**:
   - Upload receipt with amount $25.50
   - Verify amount field shows 25.50
   - Manually change to $30.00
   - Save and verify $30.00 is used (not $25.50)

3. **Receipt Removal**:
   - Attach receipt
   - Click remove button
   - Confirm deletion
   - Verify receipt is deleted from server

4. **Error Cases**:
   - Try uploading .txt file (should reject)
   - Try uploading 15MB file (should reject)
   - Upload image without text (should handle gracefully)

### OCR Accuracy Testing
Test with various receipt types:
- ✅ Restaurant receipts (usually clear)
- ✅ Gas station receipts (often has multiple amounts)
- ✅ Grocery receipts (long, complex)
- ⚠️ Handwritten receipts (low accuracy)
- ⚠️ Crumpled/damaged receipts (may fail)

## Benefits

### For Users
1. **Faster Data Entry**: No manual typing of amounts
2. **Fewer Errors**: OCR is more accurate than manual entry
3. **Better Record Keeping**: Receipt is automatically attached
4. **Mobile-Friendly**: Take photo of receipt and upload immediately
5. **Searchable**: OCR text makes receipts searchable

### For the Application
1. **Improved UX**: Streamlined transaction creation
2. **Data Richness**: More metadata for analytics
3. **Receipt Management**: Centralized storage and linking
4. **Future Features**: Enables expense categorization ML, receipt search, etc.

## Future Enhancements

### Potential Improvements
1. **Advanced OCR**: Train custom model for receipt-specific extraction
2. **Category Detection**: Auto-suggest category based on merchant name
3. **Duplicate Detection**: Warn if similar receipt already uploaded
4. **Batch Upload**: Upload multiple receipts at once
5. **Mobile Camera**: Direct camera integration (PWA)
6. **Cloud Storage**: S3/GCS integration for scalability
7. **Receipt Templates**: Learn common receipt formats for better parsing
8. **Merchant Database**: Recognize merchants and auto-fill details

## Troubleshooting

### OCR Not Working
**Issue**: Receipts upload but no auto-fill happens

**Check**:
1. Backend logs show: "Warning: OCR disabled"
2. Verify tesseract installed: `tesseract --version`
3. Verify Python packages: `pip list | grep pytesseract`

**Fix**:
```bash
# macOS
brew install tesseract
pip install pytesseract pillow

# Ubuntu/Debian
sudo apt-get install tesseract-ocr
pip install pytesseract pillow
```

### Amount Not Detected
**Issue**: Amount field not auto-filled

**Possible Reasons**:
- Receipt image quality too low
- Amount format not in expected patterns
- Multiple amounts on receipt (system picks first match)

**Solution**: Manually enter amount, system saves OCR text for reference

### Receipt Not Linked
**Issue**: Transaction created but receipt not showing in receipts modal

**Check**:
- Browser console for linking errors
- Database: `SELECT * FROM receipts WHERE transaction_id IS NULL;`

**Fix**: Can manually link using API:
```bash
curl -X PUT http://localhost:8000/api/receipts/1/link-transaction?transaction_id=5 \
  -H "Authorization: Bearer $TOKEN"
```

## Conclusion

This feature significantly enhances the transaction creation experience by:
- Reducing manual data entry
- Improving accuracy through OCR
- Streamlining receipt management
- Enabling future smart features

The implementation is production-ready with proper error handling, validation, and user feedback.


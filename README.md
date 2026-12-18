<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>InstaGo Product Tracker</title>
    <style>
        * { box-sizing: border-box; font-family: Arial, sans-serif; }
        body { max-width: 500px; margin: 20px auto; padding: 0 15px; }
        h1 { text-align: center; }
        .camera-box { text-align: center; margin-bottom: 20px; }
        .file-input { display: none; }
        .camera-btn { display: inline-block; padding: 12px 24px; background: #007bff; color: white; border-radius: 6px; cursor: pointer; font-size: 16px; }
        .preview-box { display: none; margin-bottom: 20px; text-align: center; }
        .preview-box img { max-width: 100%; height: auto; border: 1px solid #ddd; border-radius: 4px; }
        .form-group { margin-bottom: 15px; }
        label { display: block; margin-bottom: 5px; font-weight: bold; }
        input[type="text"], input[type="date"], select { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 4px; }
        .alert-row { display: flex; align-items: center; gap: 10px; }
        .save-btn { width: 100%; padding: 12px; background: #28a745; color: white; border: none; border-radius: 6px; font-size: 16px; cursor: pointer; margin-top: 10px; }
    </style>
</head>
<body>

    <h1>InstaGo Product Tracker</h1>

    <div class="camera-box">
        <label for="cameraInput" class="camera-btn">Scan Product (Camera)</label>
        <input type="file" id="cameraInput" class="file-input" accept="image/*" capture="environment">
    </div>

    <div id="previewBox" class="preview-box">
        <p>Scanned Photo:</p>
        <img id="scannedImg" src="" alt="Scanned Product">
    </div>

    <form id="productForm">
        <div class="form-group">
            <label for="productName">Product Name</label>
            <input type="text" id="productName" placeholder="Enter product name" required>
        </div>

        <div class="form-group">
            <label for="expiryDate">Expiry Date</label>
            <input type="date" id="expiryDate" required>
        </div>

        <div class="form-group">
            <label>Auto-Alert Setting</label>
            <div class="alert-row">
                <input type="text" value="5 days before expiry" disabled>
            </div>
        </div>

        <button type="submit" class="save-btn">Save Product</button>
    </form>

    <script>
        const cameraInput = document.getElementById('cameraInput');
        const previewBox = document.getElementById('previewBox');
        const scannedImg = document.getElementById('scannedImg');
        const productNameInput = document.getElementById('productName');

        cameraInput.addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(event) {
                    scannedImg.src = event.target.result;
                    previewBox.style.display = 'block';
                };
                reader.readAsDataURL(file);
            }
        });

        if ('Notification' in window) {
            Notification.requestPermission().then(function (permission) {
                if (permission === 'granted') {
                    console.log('Notification permission granted.');
                }
            });
        }

        document.getElementById('productForm').addEventListener('submit', function(e) {
            e.preventDefault();

            const name = productNameInput.value;
            const expDateStr = document.getElementById('expiryDate').value;

            if (!name || !expDateStr) {
                alert('Please enter both name and expiry date.');
                return;
            }

            const expDate = new Date(expDateStr);
            const today = new Date();
            const timeDiff = expDate.getTime() - today.getTime();
            const daysLeft = Math.ceil(timeDiff / (1000 * 3600 * 24));

            alert('Product Saved: ' + name + '\nDays remaining: ' + daysLeft);

            if (daysLeft <= 5 && daysLeft > 0) {
                if (Notification.permission === 'granted') {
                    new Notification('Expiry Alert: ' + name, {
                        body: 'This product will expire in ' + daysLeft + ' days.'
                    });
                }
            } else if (daysLeft <= 0) {
                if (Notification.permission === 'granted') {
                    new Notification('EXPIRED: ' + name, {
                        body: 'This product has expired!'
                    });
                }
            }
        });
    </script>
</body>
</html>

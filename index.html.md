<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
<meta charset="UTF-8">  
<title>نظام حسابات إنشائية</title>  
<style>  
  body { font-family: Arial, sans-serif; margin: 20px; background: #f4f5f7; }  
  .cards { display: flex; gap: 12px; margin-bottom: 18px; }  
  .card { flex: 1; background: #fff; padding: 14px; border-radius: 8px; border: 1px solid #ddd; }  
  .form, table { width: 100%; background: #fff; border-collapse: collapse; border-radius: 8px; overflow: hidden; margin-bottom: 16px; }  
  .form { padding: 14px; display: flex; flex-wrap: wrap; gap: 8px; box-sizing: border-box; }  
  input, select, button { padding: 8px 10px; font-size: 14px; }  
  button { cursor: pointer; background: #1f2937; color: #fff; border: 0; border-radius: 5px; }  
  th, td { border: 1px solid #e5e7eb; padding: 8px; text-align: right; }  
  th { background: #eef2f7; }  
  @media print { .no-print { display: none; } }  
</style>  
</head>  
<body>  
  
<div class="cards">  
  <div class="card">الكاش: <strong id="cashSum">0</strong></div>  
  <div class="card">الديون (لنا): <strong id="debtSum">0</strong></div>  
  <div class="card">إجمالي المبيعات: <strong id="totalSum">0</strong></div>  
</div>  
  
<div class="form no-print">  
  <input id="cust" placeholder="اسم الزبون">  
  <input id="item" placeholder="المادة (إسمنت، حديد...)">  
  <input id="qty" type="number" placeholder="الكمية" style="width:90px">  
  <input id="price" type="number" placeholder="السعر" style="width:100px">  
  <select id="type">  
    <option value="cash">نقد</option>  
    <option value="credit">آجل</option>  
  </select>  
  <input id="paid" type="number" placeholder="الواصل" style="width:100px">  
  <button onclick="addSale()">حفظ الفاتورة</button>  
  <button onclick="window.print()">طباعة</button>  
</div>  
  
<table>  
  <thead>  
    <tr>  
      <th>الزبون</th><th>المادة</th><th>الإجمالي</th><th>الواصل</th><th>المتبقي</th><th class="no-print">إجراء</th>  
    </tr>  
  </thead>  
  <tbody id="rows"></tbody>  
</table>  
  
<script>  
let sales = JSON.parse(localStorage.getItem('hisabati_sales') || '[]');  
  
function save() {  
  localStorage.setItem('hisabati_sales', JSON.stringify(sales));  
  render();  
}  
  
function addSale() {  
  const cust = document.getElementById('cust').value.trim();  
  const item = document.getElementById('item').value.trim();  
  const qty = +document.getElementById('qty').value || 0;  
  const price = +document.getElementById('price').value || 0;  
  const type = document.getElementById('type').value;  
  const total = qty * price;  
  const paid = type === 'cash' ? total : (+document.getElementById('paid').value || 0);  
  if (!cust || !item || total <= 0) return;  
  sales.unshift({ id: Date.now(), cust, item, total, paid });  
  save();  
}  
  
function payDebt(id) {  
  const s = sales.find(x => x.id === id);  
  if (!s) return;  
  const rem = s.total - s.paid;  
  const amt = +prompt('المتبقي: ' + rem + ' — أدخل دفعة التسديد:', rem);  
  if (!amt || amt <= 0) return;  
  s.paid = Math.min(s.total, s.paid + amt);  
  save();  
}  
  
function render() {  
  let cash = 0, debt = 0, totalAll = 0;  
  const rows = document.getElementById('rows');  
  rows.innerHTML = '';  
  sales.forEach(s => {  
    const rem = Math.max(0, s.total - s.paid);  
    cash += s.paid;  
    debt += rem;  
    totalAll += s.total;  
    rows.innerHTML += `<tr>  
      <td>${s.cust}</td><td>${s.item}</td><td>${s.total}</td><td>${s.paid}</td><td>${rem}</td>  
      <td class="no-print">${rem > 0 ? `<button onclick="payDebt(${s.id})">تسديد</button>` : 'خالص'}</td>  
    </tr>`;  
  });  
  document.getElementById('cashSum').textContent = cash;  
  document.getElementById('debtSum').textContent = debt;  
  document.getElementById('totalSum').textContent = totalAll;  
}  
render();  
</script>  
</body>  
</html>  

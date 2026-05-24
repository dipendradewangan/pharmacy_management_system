# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.




```txt
client/
│
├── public/
│   ├── favicon.ico
│   ├── logo.png
│   └── index.html
│
├── src/
│   │
│   ├── assets/
│   │   ├── images/
│   │   ├── icons/
│   │   ├── fonts/
│   │   └── styles/
│   │       ├── global.css
│   │       └── theme.css
│   │
│   ├── app/
│   │   ├── store.js
│   │   └── rootReducer.js
│   │
│   ├── api/
│   │   ├── axios.js
│   │   ├── authApi.js
│   │   ├── medicineApi.js
│   │   ├── salesApi.js
│   │   ├── purchaseApi.js
│   │   └── dashboardApi.js
│   │
│   ├── routes/
│   │   ├── AppRoutes.jsx
│   │   ├── PrivateRoute.jsx
│   │   └── RoleBasedRoute.jsx
│   │
│   ├── layouts/
│   │   ├── MainLayout.jsx
│   │   ├── AuthLayout.jsx
│   │   ├── Sidebar.jsx
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   └── Topbar.jsx
│   │
│   ├── pages/
│   │   │
│   │   ├── auth/
│   │   │   ├── Login.jsx
│   │   │   ├── ForgotPassword.jsx
│   │   │   └── ResetPassword.jsx
│   │   │
│   │   ├── dashboard/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── DashboardCards.jsx
│   │   │   ├── SalesChart.jsx
│   │   │   ├── TopSellingMedicines.jsx
│   │   │   ├── LowStockAlert.jsx
│   │   │   └── ExpiryAlert.jsx
│   │   │
│   │   ├── medicines/
│   │   │   ├── MedicineList.jsx
│   │   │   ├── AddMedicine.jsx
│   │   │   ├── EditMedicine.jsx
│   │   │   ├── MedicineDetails.jsx
│   │   │   ├── MedicineStock.jsx
│   │   │   └── ExpiryMedicines.jsx
│   │   │
│   │   ├── billing/
│   │   │   ├── BillingPage.jsx
│   │   │   ├── POSBilling.jsx
│   │   │   ├── InvoicePrint.jsx
│   │   │   ├── HoldBills.jsx
│   │   │   └── ReturnBilling.jsx
│   │   │
│   │   ├── purchase/
│   │   │   ├── PurchaseList.jsx
│   │   │   ├── AddPurchase.jsx
│   │   │   ├── PurchaseDetails.jsx
│   │   │   └── PurchaseReturn.jsx
│   │   │
│   │   ├── suppliers/
│   │   │   ├── SupplierList.jsx
│   │   │   ├── AddSupplier.jsx
│   │   │   ├── EditSupplier.jsx
│   │   │   └── SupplierLedger.jsx
│   │   │
│   │   ├── customers/
│   │   │   ├── CustomerList.jsx
│   │   │   ├── AddCustomer.jsx
│   │   │   ├── CustomerHistory.jsx
│   │   │   └── CreditCustomers.jsx
│   │   │
│   │   ├── stock/
│   │   │   ├── StockList.jsx
│   │   │   ├── StockTransfer.jsx
│   │   │   ├── StockAdjustment.jsx
│   │   │   └── LowStock.jsx
│   │   │
│   │   ├── reports/
│   │   │   ├── SalesReport.jsx
│   │   │   ├── PurchaseReport.jsx
│   │   │   ├── ProfitLoss.jsx
│   │   │   ├── GSTReport.jsx
│   │   │   ├── ExpiryReport.jsx
│   │   │   └── StockReport.jsx
│   │   │
│   │   ├── settings/
│   │   │   ├── GeneralSettings.jsx
│   │   │   ├── PharmacyProfile.jsx
│   │   │   ├── PrinterSettings.jsx
│   │   │   ├── BarcodeSettings.jsx
│   │   │   └── UserManagement.jsx
│   │   │
│   │   └── errors/
│   │       ├── NotFound.jsx
│   │       ├── Unauthorized.jsx
│   │       └── ServerError.jsx
│   │
│   ├── components/
│   │   │
│   │   ├── common/
│   │   │   ├── Button.jsx
│   │   │   ├── Input.jsx
│   │   │   ├── Modal.jsx
│   │   │   ├── Table.jsx
│   │   │   ├── Loader.jsx
│   │   │   ├── Pagination.jsx
│   │   │   ├── SearchBox.jsx
│   │   │   ├── Select.jsx
│   │   │   ├── Card.jsx
│   │   │   ├── Badge.jsx
│   │   │   ├── Toast.jsx
│   │   │   └── ConfirmDialog.jsx
│   │   │
│   │   ├── dashboard/
│   │   ├── medicines/
│   │   ├── billing/
│   │   ├── purchase/
│   │   ├── reports/
│   │   └── charts/
│   │
│   ├── redux/
│   │   │
│   │   ├── slices/
│   │   │   ├── authSlice.js
│   │   │   ├── medicineSlice.js
│   │   │   ├── salesSlice.js
│   │   │   ├── purchaseSlice.js
│   │   │   ├── supplierSlice.js
│   │   │   ├── customerSlice.js
│   │   │   ├── stockSlice.js
│   │   │   └── dashboardSlice.js
│   │   │
│   │   └── hooks/
│   │       ├── useAuth.js
│   │       └── usePermission.js
│   │
│   ├── hooks/
│   │   ├── useDebounce.js
│   │   ├── usePagination.js
│   │   ├── useBarcodeScanner.js
│   │   └── useInvoicePrint.js
│   │
│   ├── utils/
│   │   ├── constants.js
│   │   ├── formatCurrency.js
│   │   ├── formatDate.js
│   │   ├── gstCalculator.js
│   │   ├── stockHelpers.js
│   │   └── invoiceGenerator.js
│   │
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   ├── ThemeContext.jsx
│   │   └── NotificationContext.jsx
│   │
│   ├── services/
│   │   ├── authService.js
│   │   ├── medicineService.js
│   │   ├── billingService.js
│   │   ├── purchaseService.js
│   │   └── reportService.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── .env
├── package.json
├── vite.config.js
├── tailwind.config.js
└── README.md
```

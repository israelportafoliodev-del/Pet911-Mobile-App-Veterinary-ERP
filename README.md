# Pet911 · Mobile App & Veterinary ERP

Pet911 pairs a Flutter app for pet owners with an Angular ERP for veterinary teams. This case study describes the two interfaces and the integration work needed to support them as one product.

## Mobile app

The Flutter app includes pet profiles, QR code scanning, maps, and appointment scheduling. The Pet911 backend handles sign-in and issues the session tokens the app uses to make authenticated API requests.

## Veterinary ERP

The Angular ERP has modules for appointments, medical records, exam files, inventory, and point of sale. These modules represent the clinic side of the product, from managing visits to tracking supplies and sales.

## Integration

```mermaid
flowchart LR
    A["Pet owner · Flutter app"] --> B["Pet911 backend"]
    C["Veterinary team · Angular ERP"] -. "End-to-end integration pending verification" .-> B
```

Appointments are a workflow shared by both interfaces. The release acceptance test is to book a visit in the app, confirm that it appears for the correct clinic in the ERP, and verify that the owner sees the updated status. This workflow has yet to be validated end to end in a release environment.

## Release status

The mobile app, ERP, and backend are under development. Commercial release readiness depends on validating the shared workflows, verifying data isolation between clinics, and testing a signed mobile build against a production-like environment.

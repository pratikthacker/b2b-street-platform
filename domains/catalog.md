# Catalog Domain

## Structure & Media

- **Hierarchy**: Common parent `Product` groups variant-level `ProductSku` records.
- **Images**: Attached at the `ProductSku` level (not parent `Product` level).
- **S3 Hierarchy**: `<company_id>/products/<category_slug>/<product_handle>/<filename>`, served via CloudFront CDN (`aws.s3.cdnHost`).

## Onboarding & Batch Import

- **Excel Import**: Implemented in `easylyf-om` using Spring Batch and Apache POI (`spring-batch-excel`).
- **GST Modes**: Imports and updates must support both GST-enabled and GST-disabled suppliers.
- **HSN Codes**: Populate HSN values only when 100% certain; leave uncertain items blank for the supplier to update.

## Search

- Catalog discovery uses **Qdrant** hybrid/vector search (`VectorSearchService`) powered by Gemini embeddings (`spring.ai.openai.*` configured with Gemini base URL).
- Note: Some legacy method names in `ProductService` still contain `Lucene` even though search is backed by Qdrant.

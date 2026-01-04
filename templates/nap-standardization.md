# NAP 标准化模板

## HTML 代码示例

```html
<div class="nap" itemscope itemtype="https://schema.org/LocalBusiness">
  <h3 itemprop="name">商家正式名称</h3>
  <div itemprop="address" itemscope itemtype="https://schema.org/PostalAddress">
    <span itemprop="streetAddress">123 Main Street, Suite 100</span><br>
    <span itemprop="addressLocality">San Francisco</span>,
    <span itemprop="addressRegion">CA</span>
    <span itemprop="postalCode">94102</span>
  </div>
  <div>
    Phone: <span itemprop="telephone">+1 (415) 555-0123</span>
  </div>
</div>
```

The following code is being archived. This was needed when the projectiles were of irregular shape and had a defined front.

```javascript
Projectile.prototype.draw = function(ctx) {
    ctx.save();
    ctx.translate(this.px + this.sheet.frameWidth / 2,
                  this.py + this.sheet.frameHeight / 2);
    switch (this.snapFace) {
        case "down": ctx.rotate(Math.PI / 2);   break;
        case "left": ctx.rotate(Math.PI);       break;
        case "up":   ctx.rotate(Math.PI * 1.5); break;
    }
    this.fire.draw(ctx, -this.sheet.frameWidth / 2,
                        -this.sheet.frameHeight / 2);
    ctx.restore();
}
```
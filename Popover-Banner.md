A responsive banner that floats at the bottom of the screen. Has previously been used to display an order threshhold i.e. 'Spend another £3.50 and get XX free'.

**How it works:**
- Add it in to benefits-header content slot/asset.
- Customise the CSS and JS to fit the purpose (it is currently configured to watch for updates to the basket spend and update the text shown to reflect the state of the basket)

**Code required:**
```html
<style>
#popoverButton {
    cursor:pointer;
    font-weight:200;
    font-size:1.2em;
}
#popoverButton:hover {
    color:#fff;
}
#popoverButton strong {
    color:#FEAF00;
    font-weight:400;
}
#popoverButton div {
    cursor:pointer;
    color:#231f20;
    background-color:#a39161;
    padding: 7px;
    margin-left: 10px;
    font-weight:400;
    display:inline;
}
#popoverButton div:hover {
    background-color:#B7A87F;
}
@media (max-width:580px) {
    #popoverButton {
        font-size:1.1em;
    }
    #popoverButton div {
        display:none;
    }
}
@media (max-width:480px) {
    #popoverButton {
        font-size:1em;
        letter-spacing:-0.01em;
    }
}
@media (max-width:340px) {
    #popoverButton {
        font-size:0.9em;
        letter-spacing:-0.02em;
    }
}
@media (max-width:299px) {
    #popoverBanner {
        display:none;
    }
}
#popoverBanner {
    background-color:#231f20;
    background-color:rgba(35, 31, 32,0.9);
    color:white;
    height:50px;
    line-height:50px;
    width:100%;
    position:fixed;
    bottom:0;
    left:0;
    text-align:center;
    z-index:12000;
    display:none;
}
</style>
<div id="popoverBanner">
    <a id="popoverButton" href="$httpUrl('Search-Show', 'cgid', 'sex-toys-special-offers-50-percent')$"></a>
</div>
<script>
    defer(function($) {
        var offerMessage = '';
        function updateOfferText() {
            var v = universal_variable.basket;
            if (v.subtotal < 10) {
                if (v.subtotal <= 0) {
                    offerMessage = 'SPEND <strong>OVER £10.00</strong> TO GET A HALF PRICE SEX TOY! <div>SEE OFFER</div>';
                } else {
                    var priceDiff = 10 - v.subtotal;
                    offerMessage = 'SPEND <strong>£' + priceDiff.toFixed(2) +' MORE</strong> TO GET A HALF PRICE SEX TOY! <div>SEE OFFER</div>';
                }
            } else if (v.subtotal >= 10) {
                offerMessage = 'YOU QUALIFY FOR A HALF PRICE SEX TOY! <div>SEE OFFER</div>';
            }
            $('#popoverButton').html(offerMessage);
        }
        updateOfferText();
        $(document).ajaxComplete(function(e,x,o) {
            updateOfferText();
        });
        $('.add-to-cart').on('click',function(){
            updateOfferText();
        });
        var timedOffer = setTimeout(function(){ updateOfferText(); }, 600); timedOffer;
        $('#popoverBanner').fadeIn();
    })
</script>
```
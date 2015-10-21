# Size Selector

**Description:** A dropdown component that allows user to filter a category by size.

**Code example:**
``html
<style>
    .category_highlights__item.clearancebox img {
        box-sizing: border-box;
        border-color: black;
        border-style: solid;
        border-width: 2px;
    }
    .offers_page {
        max-width:964px;
        margin:0 auto;
    }
    .banner--full_width img {
        width:100%;
        box-sizing:border-box;
        vertical-align:bottom;
    }
    .banner--third_width {
        float: left;
        width:33%;
    }
    .banner--third_width img {
        width:100%;
        box-sizing:border-box;
        vertical-align:bottom;
    }

    .banner--third_width img {
        -webkit-transition: all 1s ease;
        -moz-transition: all 1s ease;
        -o-transition: all 1s ease;
        -ms-transition: all 1s ease;
        transition: all 1s ease;
    }

    .banner--third_width:hover img {
        -webkit-filter: grayscale(80%);
        filter: grayscale(80%);
    }

    .SizeForm {
        box-sizing:border-box;
        background-color: #000000;
        color: #fff;
        text-align: center;
        font-family: Century Gothic, Arial, sans-serif;
        text-transform: uppercase;
        font-size: 16px;
        padding: 1.7em 0.7em 1.6em 0.5em;
        float: left;
        display:block;
        clear:both;
        width:100%;
        margin-bottom: 20px;
    }
    p.sizeTitle {
        font-size: 150%;
        float: left;
        padding: 0.4em 0 0.5em 4em;
        margin:0 0;
    }
    .styled-select select {
        background: 0 0;
        width: 268px;
        padding: 5px;
        font-size: 16px;
        line-height: 1;
        border: 0;
        border-radius: 0;
        height: 34px;
        -webkit-appearance: none;
        color: #333;
        -moz-appearance: window;
    }
    .styled-select {
        width: 240px;
        height: 34px;
        overflow: hidden;
        background: url('images/down_arrow_select.jpg?$staticlink$') no-repeat right #fff;
        border: 1px solid #ccc;
        display: inline-block;
    }
    @media screen and (max-width:640px) {
        .banner--full_width img {
            width:100%;
        }
        .banner--third_width {
            width: 50%;
        }
        .SizeForm {
            width: 100%;
        }
        p.sizeTitle {
            padding:0.4em 0 0.5em 0.5em;
            float:none;
            margin-top:0;
        }
    }
    @media screen and (max-width:430px) {
        .banner--third_width {
            width: 100%;
        }
    }
    </style>
    <div>
        <a class="banner--full_width" href="$httpUrl('Search-Show','cgid','special-offers-sale')$">
            <img src="images/pods2015/offer-clearance.jpg?$staticlink$">
        </a>
    </div>
    <form name="formShopSize" class="SizeForm" method="post" action="$httpUrl('Search-Show','cgid','special-offers-sale')$">
        <p class="sizeTitle">SHOP BY SIZE:</p>
        <div class="styled-select">
            <label>
                <select name="SizeSelect" id="SizeSelect" onchange="sizeSelector('$httpUrl('Search-Show','cgid','special-offers-sale')$','SizeSelect');">
                    <option selected="selected" value="">Bra Size</option>
                    <option value="32A">32A</option>
                    <option value="32B">32B</option>
                    <option value="32C">32C</option>
                    <option value="32D">32D</option>
                    <option value="32DD">32DD</option>
                    <option value="32E">32E</option>
                    <option value="32F">32F</option>
                    <option value="32G">32G</option>
                    <option value="34A">34A</option>
                    <option value="34B">34B</option>
                    <option value="34C">34C</option>
                    <option value="34D">34D</option>
                    <option value="34DD">34DD</option>
                    <option value="34E">34E</option>
                    <option value="34F">34F</option>
                    <option value="34G">34G</option>
                    <option value="36A">36A</option>
                    <option value="36B">36B</option>
                    <option value="36C">36C</option>
                    <option value="36D">36D</option>
                    <option value="36DD">36DD</option>
                    <option value="36E">36E</option>
                    <option value="36F">36F</option>
                    <option value="36G">36G</option>
                    <option value="38B">38B</option>
                    <option value="38C">38C</option>
                    <option value="38D">38D</option>
                    <option value="38DD">38DD</option>
                    <option value="38E">38E</option>
                    <option value="38F">38F</option>
                    <option value="38G">38G</option>
                    <option value="40E">40E</option>
                    <option value="40F">40F</option>
                    <option value="42DD">42DD</option>
                    <option value="42F">42F</option>
                </select>
            </label>
        </div>
        <div class="styled-select">
            <label>
                <select name="SizeSelect2" id="SizeSelect2" onchange="sizeSelector('$httpUrl('Search-Show','cgid','special-offers-sale')$','SizeSelect2');">
                    <option selected="selected" value="">Clothing Size</option>
                    <option value="8">8</option>
                    <option value="10">10</option>
                    <option value="12">12</option>
                    <option value="14">14</option>
                    <option value="16">16</option>
                    <option value="18">18</option>
                    <option value="20">20</option>
                    <option value="22">22</option>
                    <option value="24">24</option>
                    <option value="SMALL">Small</option>
                    <option value="MEDIUM">Medium</option>
                    <option value="LARGE">Large</option>
                </select>
            </label>
        </div>
    </form>
    <script type="text/javascript">
    function sizeSelector(categoryUrl, sizeId) {
        var size = document.getElementById(sizeId).value;
        if ( size && size != "" ){
            categoryUrl += '#prefn1=size&prefv1=' + size;
            window.location.href = categoryUrl;
        } else {
            alert('Please select a size.');
        }
    }
    </script>
``
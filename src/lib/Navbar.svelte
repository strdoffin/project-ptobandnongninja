<script>
    
    let {totalmoney} = $props();

   
</script>

<div class="relative w-screen h-20 bg-[url(/navbar_Bg.jpg)]">
    <div
        class="relative z-5 bg-[url('/moneyshow.png')] w-screen h-20 bg-no-repeat bg-right"
    >
        <div
            class="absolute mt-6 right-10 w-screen text-right text-2xl text-amber-100"
        >
            {totalmoney}฿
        </div>
    </div>
</div>

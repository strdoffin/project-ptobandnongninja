<script>
    import { goto } from "$app/navigation";
  import { onMount } from "svelte";
  import Navbar from "$lib/Navbar.svelte";

  let toggleMoney = $state(false);
 
  let mclick = $state(0);
  let txtmsg;
  var totalmoney= $state(0);
  var itv;
  onMount(() => {
    if (localStorage.getItem("totalmoney") !== null)
      totalmoney = JSON.parse(localStorage.getItem("totalmoney"));
    else totalmoney = 0;
  });

  function Donate(money) {
    totalmoney = totalmoney * 1 + money;
    localStorage.setItem("totalmoney", totalmoney);
    mclick = money;
    ShowMoney();
  }
  function StealDonate() {
    totalmoney = 0;
    localStorage.removeItem("totalmoney");
    txtmsg = "อ๊ากกกก โดนขโมบเงิน";
    toggleMoney = true;
    setInterval(function () {
      toggleMoney = false;
    }, 2000);
  }
  function ShowMoney() {
    toggleMoney = true;

    txtmsg = "ขอบคุณที่สมทบทุน +" + mclick + "฿";
    setInterval(function () {
      toggleMoney = false;
    }, 2000);

    if( totalmoney>=2000){
    goto('/Map')
totalmoney = 0;
    localStorage.removeItem("totalmoney");
    }
  }
</script>
<Navbar totalmoney={totalmoney}/>
<div class=" bg-[url('/donate_bg.jpg')] bg-cover bg-center w-screen h-screen">
  <div
    class="flex flex-col justify-center items-center w-screen h-screen"
    style="height:calc(100vh-50px))"
  >
    <div id="qr" class="z-10 mt-15 bg-white rounded-[50px] w-100 h-100">
      <div
        class="bg-[url('/qr.jpg')] bg-cover bg-center rounded-[30px] w-75 h-90 mt-2 ml-13"
      ></div>
    </div>

    <div class="inline-block m-20 text-center">
      <button
        id="1000B"
        title="1000B"
        onclick={() => {
          Donate(1000);
        }}
        class="drop-shadow-xl m-2 bg-[url('/1000b.jpg')] bg-cover bg-center rounded-[8px] w-40 h-18 -rotate-10 hover:-rotate-15"
      ></button>
      <button
        title="500B"
        id="500B"
        onclick={() => {
          Donate(500);
        }}
        class="drop-shadow-xl m-2 bg-[url('/500b.jpg')] bg-cover bg-center m-2 rounded-[8px] w-40 h-18 -rotate-10 hover:-rotate-15"
      ></button>
      <button
        title="100B"
        id="100B"
        onclick={() => {
          Donate(100);
        }}
        class="drop-shadow-xl m-2 bg-[url('/100b.jpg')] bg-cover bg-center m-2 rounded-[8px] w-40 h-18 -rotate-10 hover:-rotate-15"
      ></button>
      <button
        title="50B"
        id="50B"
        onclick={() => {
          Donate(50);
        }}
        class="drop-shadow-xl m-2 bg-[url('/50b.jpg')] bg-cover bg-center m-2 rounded-[8px] w-40 h-18 -rotate-10 hover:-rotate-15"
      ></button>
      <button
        title="20B"
        id="20B"
        onclick={() => {
          Donate(20);
        }}
        class="drop-shadow-xl m-2 bg-[url('/20b.jpg')] bg-cover bg-center m-2 rounded-[10px] w-40 h-18 -rotate-10 hover:-rotate-15"
      ></button>
      <button
        id="10B"
        title="10B"
        onclick={() => {
          Donate(10);
        }}
        class="drop-shadow-xl m-2 bg-[url('/10b.jpg')] bg-cover bg-center m-2 rounded-[100px] w-18 h-18 hover:scale-105"
      ></button>
      <button
        title="5B"
        id="5B"
        onclick={() => {
          Donate(5);
        }}
        class="drop-shadow-xl m-2 bg-[url('/5b.jpg')] m-2 bg-cover bg-center rounded-[100px] w-18 h-18 hover:scale-105"
      ></button>
      <button
        title="1B"
        id="1B"
        onclick={() => {
          Donate(1);
        }}
        class="drop-shadow-xl m-2 bg-[url('/1b.jpg')] m-2 bg-cover bg-center rounded-[100px] w-18 h-18 hover:scale-105"
      ></button>
      <button
        title="SB"
        id="SB"
        onclick={() => {
          StealDonate();
        }}
        class="ml-5drop-shadow-xl m-2 bg-[url('/steal.png')] w-63 h-30 hover:scale-105"
      ></button>
    </div>
    {#if toggleMoney}
      <div id="tgmoney" class="fixed z-20 w-screen h-50 pointer-events-none">
        <div
          class="fixed bg-[url('/msgbox.png')] h-[150px] w-[462px] left-[calc(50%-231px)] text-center text-amber-200 text-2xl"
        >
          <br /><br />{txtmsg}
        </div>
      </div>
   {/if} 
  </div>
</div>

<style>
  @keyframes slide-up {
    from {
      transform: translateY(100vh);
    }
    to {
      transform: translateY(0);
    }
  }

  #qr {
    animation: slide-up 1s ease-out forwards;
  }
  button {
    transition: 1s ease-out forwards;
  }

  #tgmoney {
    animation: slideUpFade 1s ease-out forwards;
  }

  @keyframes slideUpFade {
    0% {
      opacity: 1;
      transform: translateY(0);
    }
    100% {
      opacity: 0;
      transform: translateY(-20px);
    }
  }
</style>

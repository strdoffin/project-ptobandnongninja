<script>
    import { goto } from "$app/navigation";
    import { redirect } from "@sveltejs/kit";
    import { onMount } from "svelte";
    let x = $state(0);
    let tran = $state(0);
    let minus = $state("");
    let pose = $state("idle");
    let togglepop = $state(false);
    onMount(() => {
        let timer;

        const btnR = document.getElementById("btnR");

        btnR.addEventListener("mousedown", () => {
            tran = 0;
            minus = "";
            timer = setInterval(() => {
                Right();
                tran = 0.5;
            }, 100);
        });

        btnR.addEventListener("mouseup", () => clearInterval(timer));
        btnR.addEventListener("mouseleave", () => {
            clearInterval(timer);
            pose = "idle";
        });

        const btnL = document.getElementById("btnL");

        btnL.addEventListener("mousedown", () => {
            minus = "-";
            tran = 0;
            timer = setInterval(() => {
                Left();
                tran = 0.5;
            }, 100);
        });

        btnL.addEventListener("mouseup", () => clearInterval(timer));
        btnL.addEventListener("mouseleave", () => {
            clearInterval(timer);
            pose = "idle";
        });

        const btnA = document.getElementById("btnA");
        btnA.addEventListener("mousedown", () => {
            timer = setInterval(() => {
                Attack();
            }, 100);
        });

        btnA.addEventListener("mouseup", () => clearInterval(timer));
        btnA.addEventListener("mouseleave", () => {
            clearInterval(timer);
            pose = "idle";
        });
    });
function RE(){
   
  goto('/')
}
    function Right() {
        if (x < window.innerWidth / 20) {
            x = x + 1;
            pose = "run";
        }
        if (x >= window.innerWidth / 20 - 7) {
            togglepop = true;
           RE();
        }
    }

    function Left() {
        if (x > 1) {
            x = x - 1;
            pose = "run";
        }
    }
    function Attack() {
        pose = "attack";
    }
</script>

<div
    class=" relative bg-[url('/map_bg.jpg')] bg-no-repeat bg-size-[auto_1000px] bg-left h-screen"
>
<div
    class="pointer-events-none z-50 w-full absolute bg-[url('/map_bgov.png')] bg-no-repeat bg-size-[auto_1000px] bg-left h-screen"
>
</div>
    <button
        id="btnL"
        class="mt-10 ml-[calc(50%-200px)] bg-[url('/btnL.png')] bg-no-repeat bg-contain w-30 h-30 hover:scale-105"
    ></button>
    <button
        id="btnA"
        class=" ml-5 bg-[url('/btnA.png')] bg-no-repeat bg-contain w-30 h-30 hover:scale-105"
    ></button>
    <button
        id="btnR"
        class="ml-5 bg-[url('/btnR.png')] bg-no-repeat bg-contain w-30 h-30 hover:scale-105"
    ></button>

    <div class="relative w-screen">
        <div
            id="pt"
            class="absolute mt-[47vh] h-35 w-35 {minus}scale-x-100"
            style="left: {x}rem; transition: {tran}s  "
        >
            <img src="/ninja1_{pose}.gif" />
        </div>
        {#if togglepop}
            <div id="pop" class="fixed z-20 w-screen h-50">
                <div
                    class="fixed bg-[url('/msgbox.png')] h-[150px] w-[462px] left-[calc(50%-231px)] text-center text-amber-200 text-2xl"
                >
                    <br /><br /><a href="http://www.google.com"
                        >เข้าสู่เนื้อหากันนนน
                    </a>
                </div>
            </div>
        {/if}
    </div>
</div>

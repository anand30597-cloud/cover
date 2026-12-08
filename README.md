# Ex.06 Book Front Cover Page Design
## Date:08/12/2026
## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```
book.html

<!DOCTYPE html>
<html>
<head>
    <title>My Book Cover</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: #20252b;
            font-family: Georgia, serif;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 20px;
            padding: 30px;
        }

        /* BOOK COVER */
        .book {
            width: 380px;
            height: 570px;
            position: relative;
            overflow: hidden;

            background-image:
                linear-gradient(
                    180deg,
                    rgba(8, 35, 48, 0.35),
                    rgba(8, 35, 48, 0.05) 45%,
                    rgba(8, 35, 48, 0.65)
                ),
                url("backck.jpg.jpg");

            background-size: cover;
            background-position: center;

            border: 5px solid white;
            box-shadow: 0 15px 40px rgba(0,0,0,0.6);
        }

        /* DECORATIVE BORDER */
        .border {
            position: absolute;
            inset: 12px;
            border: 1px solid rgba(255,255,255,0.8);
            z-index: 5;
            pointer-events: none;
        }

        /* TOP BRAND */
        .brand {
            position: absolute;
            top: 28px;
            left: 25px;
            color: white;
            font-family: Arial;
            font-size: 12px;
            font-weight: bold;
            letter-spacing: 2px;
            z-index: 6;
        }

        .brand-line {
            width: 80px;
            height: 2px;
            background: white;
            margin-top: 8px;
        }

        /* TITLE */
        .title {
            position: absolute;
            top: 100px;
            left: 20px;
            right: 20px;
            text-align: center;
            color: white;
            font-size: 35px;
            line-height: 1.3;
            font-weight: bold;
            text-shadow: 2px 3px 8px #234;
            z-index: 6;
        }

        /* SUBTITLE */
        .subtitle {
            position: absolute;
            top: 235px;
            left: 20px;
            right: 20px;
            color: white;
            text-align: center;
            font-family: Arial;
            font-size: 14px;
            letter-spacing: 1px;
            z-index: 6;
        }

        /* QUOTE */
        .quote {
            position: absolute;
            left: 25px;
            bottom: 190px;
            width: 170px;
            color: white;
            font-size: 15px;
            font-style: italic;
            line-height: 1.6;
            text-shadow: 1px 2px 5px black;
            z-index: 6;
        }

        /* CHARACTER IMAGE */
        .character {
            position: absolute;
            right: 22px;
            bottom: 75px;
            width: 155px;
            height: 230px;

            object-fit: cover;
            object-position: center top;

            border: 4px solid white;
            box-shadow: 0 5px 15px rgba(0,0,0,0.5);

            z-index: 4;
        }

        /* EDITION */
        .edition {
            position: absolute;
            bottom: 65px;
            left: 25px;
            color: white;
            font-family: Arial;
            font-weight: bold;
            font-size: 13px;
            letter-spacing: 1px;
            z-index: 6;
        }

        /* FOOTER LINE */
        .line {
            position: absolute;
            bottom: 53px;
            left: 25px;
            right: 25px;
            height: 1px;
            background: white;
            z-index: 6;
        }

        /* AUTHOR */
        .author {
            position: absolute;
            bottom: 25px;
            left: 25px;
            color: white;
            font-size: 15px;
            font-weight: bold;
            z-index: 6;
        }

        /* PUBLISHER */
        .publisher {
            position: absolute;
            bottom: 25px;
            right: 25px;
            color: white;
            font-family: Arial;
            font-size: 12px;
            font-weight: bold;
            z-index: 6;
        }

        /* SPECIAL EDITION BADGE */
        .badge {
            position: absolute;
            top: 65px;
            right: 25px;
            padding: 6px 10px;
            color: white;
            background: rgba(15, 70, 85, 0.65);
            border: 1px solid white;
            border-radius: 15px;
            font-family: Arial;
            font-size: 9px;
            letter-spacing: 1px;
            z-index: 6;
        }

        /* PRINT BUTTON */
        .print-btn {
            padding: 12px 30px;
            background: #b8e5e9;
            color: #17343d;
            border: none;
            border-radius: 25px;
            font-size: 15px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }

        .print-btn:hover {
            background: white;
            transform: scale(1.05);
        }

        @media print {
            body {
                background: white;
                padding: 0;
            }

            .book {
                box-shadow: none;
                border: 5px solid white;
            }

            .print-btn {
                display: none;
            }

            @page {
                margin: 0;
            }
        }

    </style>
</head>

<body>

    <div class="book">

        <div class="border"></div>

        <div class="brand">
            ZYNXX PUBLICATIONS
            <div class="brand-line"></div>
        </div>

        <div class="badge">
            SPECIAL EDITION
        </div>

        <div class="title">
            THE<br>
            SHADOW<br>
            WORLD
        </div>

        <div class="subtitle">
            A JOURNEY BEYOND IMAGINATION
        </div>

        <div class="quote">
            "Every shadow has a story waiting to be discovered."
        </div>

        <img src="myphoto.png" class="character">

        <div class="edition">
            EXTENDED EDITION
        </div>

        <div class="line"></div>

        <div class="author">
            By Anand
        </div>

        <div class="publisher">
            ZYNXX
        </div>

    </div>

    <button class="print-btn" onclick="window.print()">
        PRINT BOOK COVER
    </button>

</body>
</html>
```


## OUTPUT:

![alt text](<Screenshot (53).png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.

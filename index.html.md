<!DOCTYPE html>
<html lang="en" class="no-js">
	<head>
		<meta charset="UTF-8" />
		<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1"> 
		<meta name="viewport" content="width=device-width, initial-scale=1.0"> 
		<title>Саратовский НПЗ</title>
		<meta name="description" content="Fullscreen Pageflip Layout with BookBlock" />
		<meta name="keywords" content="fullscreen pageflip, booklet, layout, bookblock, jquery plugin, flipboard layout, sidebar menu" />
		<meta name="author" content="Codrops" />
		<link rel="shortcut icon" href="../favicon.ico"> 
		<link rel="stylesheet" type="text/css" href="css/jquery.jscrollpane.custom.css" />
		<link rel="stylesheet" type="text/css" href="css/bookblock.css" />
		<link rel="stylesheet" type="text/css" href="css/custom.css" />
		<script src="js/modernizr.custom.79639.js"></script>
	</head>
	<body>
		<div id="container" class="container">
			<div class="menu-panel">
				<h3>Оглавление</h3>
  					<ul id="menu-toc" class="menu-toc">
						<li class="menu-toc-current"><a href="#page_content">Оглавле</a></li>
						<li><a href="#page_2_3">Поздравления руководства</a></li>
						<li><a href="#page_8_9">Общая информация о предприятии</a></li>
						<li><a href="#page_8_9">Знакомтесь, Саратовский нефтеперерабатывающий завод</a></li>
						<li><a href="#page_12_13">От качества продукции - к качеству управления</a></li>
						<li><a href="#page_14_15">Приоритет - безопасность человека</a></li>
						<li><a href="#page_16_17">Мы не унаследовали землю у наших отцов, мы взяли ее в долг у наших детей</a></li>
						<li><a href="#page_18_19">Кузница кадров</a></li>
						<li><a href="#page_20_21">Забота о самом ценном - о человеке</a></li>
						<li><a href="#page_22_23">Начало</a></li>
						<li><a href="#page_24_25">Почему Саратов?</a></li>
						<li><a href="#page_38_39">1932 год. Прорыв</a></li>
					</ul>
			</div>
			<div class="bb-custom-wrapper">
				<div id="bb-bookblock" class="bb-bookblock">
					<div class="bb-item" id="page_content">
						<p><a href="#page_14_15">Приоритет - безопасность человека</a></p>
					</div>
					<div class="bb-item" id="page_2_3">
						<div class="content">
							<p><img src="page/page_2_3.png"></p>
						</div>
					</div>
					<div class="bb-item">
						<div class="content">
							<p><img src="page/page_4_5.png"></p>
						</div>
					</div>
					<div class="bb-item">
						<div class="content">
							<p><img src="page/page_6_7.png"></p>
						</div>
					</div>
					<div class="bb-item" id="page_8_9">
						<div class="content">
							<p><img src="page/page_8_9.png"></p>
						</div>
					</div>
					<div class="bb-item">
						<div class="content">
							<p><img src="page/page_10_11.png"></p>
						</div>
					</div>
					<div class="bb-item" id="page_12_13">
						<div class="content">
							<p><img src="page/page_12_13.png"></p>
						</div>
					</div>
					<div class="bb-item" id="page_14_15">
						<div class="content">
							<p><a name="page_14_15"><img src="page/page_14_15.png"></a></p>
						</div>
					</div>
					<div class="bb-item" id="page_16_17">
						<div class="content">
							<p><img src="page/page_16_17.png"></p>
						</div>
					</div>
					<div class="bb-item" id="page_18_19">
						<div class="content">
							<p><img src="page/page_18_19.png"></p>
						</div>
					</div>
					<div class="bb-item" id="page_20_21">
						<div class="content">
							<p><img src="page/page_20_21.png"></p>
						</div>
					</div>
					<div class="bb-item" id="page_22_23">
						<div class="content">
							<p><img src="page/page_22_23.png"></p>
						</div>
					</div>
					<div class="bb-item" id="page_24_25">
						<div class="content">
							<p><img src="page/page_24_25.png"></p>
						</div>
					</div>
					<div class="bb-item">
						<div class="content">
							<p><img src="page/page_26_27.png"></p>
						</div>
					</div>
					<div class="bb-item">
						<div class="content">
							<p><img src="page/page_28_29.png"></p>
						</div>
					</div>
					<div class="bb-item">
						<div class="content">
							<p><img src="page/page_30_31.png"></p>
						</div>
					</div>
					<div class="bb-item">
						<div class="content">
							<p><img src="page/page_32_33.png"></p>
						</div>
					</div>
					<div class="bb-item">
						<div class="content">
							<p><img src="page/page_34_35.png"></p>
						</div>
					</div>
					<div class="bb-item">
						<div class="content">
							<p><img src="page/page_36_37.png"></p>
						</div>
					</div>
					<div class="bb-item" id="page_38_39">
						<div class="content">
							<p><img src="page/page_38_39.png"></p>
						</div>
					</div>
				</div>
				
				<nav>
					<span id="bb-nav-prev">&larr;</span>
					<span id="bb-nav-next">&rarr;</span>
				</nav>

				<span id="tblcontents" class="menu-button">Оглавление</span>

			</div>
				
		</div><!-- /container -->
		<script src="js/jquery.min.js"></script>
		<script src="js/jquery.mousewheel.js"></script>
		<script src="js/jquery.jscrollpane.min.js"></script>
		<script src="js/jquerypp.custom.js"></script>
		<script src="js/jquery.bookblock.js"></script>
		<script src="js/page.js"></script>
		<script>
			$(function() {
				Page.init();
			});
            var menuWidth = $('.menu-panel').outerWidth();
            $('#container').css('padding-left',menuWidth/2+'px')
            $('.bb-item').outerHeight($(window).outerHeight()).outerWidth($(window).outerWidth()-menuWidth).css('margin-left',menuWidth/2+'px')
            $('img').each(function(){
                $(this).outerHeight($(window).outerHeight());
                $(this).outerWidth($(window).outerWidth()-menuWidth);
                //$(this).css('margin-left',menuWidth/2+'px');
            })
   		</script>
   		<script src="js/touch.js"></script>
	</body>
</html>

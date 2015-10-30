``` html
<!DOCTYPE html>
<!--
 Comments would be included in the character limit, so this comment gets cut off
 here
-->
<html>
	<body>
		<div>
			<div>
				<div>
					<div>
						<p>
							Indents count towards the limit, so this line is cut
							here
						</p>
						
						<p>Single line paragraphs are still ok</p>
						
						<p>But multi-line paragraphs with the p element on the
							same lines (like this) are not</p>
							
						<p>
							A link can be inline, like <a href="short">this,</a>
							but if it would make the line too long
							<a href= "reallyverysuperblyfantasticallyextremelylonglinklikemorethaneightycharacterskindoflonglongimtalkinglooooooooooooooooooong">
								it should be on a seperate line
							</a>
							Medium links can occupy their own line with
							<a href="asortofmediumlengthoflink">inline tags</a>
							provided that they dont exceede the limit
							
							And, like for paragraphs <a href="notgood"> inline
							tags </a> on different lines are bad
						</p>
						<p>
							Finally, common sense should be employed.
							A 10-letter word that is 2 characters over the limit
							is fine.
							As a general rule though, if there is any whitespace
							past 80 characters, it should be a new line. Even one
							word.
						</p>
					</div>
				</div>
			</div>
		</div>
	</body>
</html>
```
Welcome to the AR_POR wiki!

Writing with the ABB IRB120

The writing 

The alfabet

To be able to write all words with the ABB IRB120 all of the letters had to be programmed in the code.
For every letter there is an xOffset, yOffset and a safeOffset. The xOffset is for the space between the bottom of the letter and the horizontal axis of the robot. The same goes for the yOffset but this is the space between the the left part of the letter and the vertical axis of the robot. The safeOffset is the space the pencil has to be lifted when it has to chance location and doesn't want to write on the paper. The parameter step is used to make the letter bigger or smaller, the max dimensions of a letter are (10xstep) x (10xstep). The parameters yOffset is also used to write all the letters next to each other. After every letter the yOffset will be lowered with 10xstep and a litle space so the next letter can be written next to the letter. At the beginning, when the word has been given, the program will check how many letters are in the word and will than set a proper yOffset for the first letter to make sure the text is centered in relation to the base of the robot. 
As an example of the code: The letter T
//T
EigenSTL::vector_Affine3d createT(EigenSTL::vector_Affine3d points, float safeOffset, float xOffset, float yOffset, float step) // Krijg een vector met de parameters point, safeOffset, xOffset, yOffset en step.
{
//Offset
  for (unsigned int i = 0; i < 1; i++) // De offset vereist maar 1 stap dus na een keer doorlopen zal die naar de volgende for loop gaan.
  {
    Eigen::Affine3d pose;
    pose = Eigen::Translation3d((xOffset + step *10), yOffset, safeOffset); // De pen begint rechtsboven.
    points.push_back(pose);// Geef de punt mee aan de vector.
  } 	
  //Part 1/2
  for (unsigned int i = 0; i < 11; i++)// Dit gedeelte van de T word in 10 stappen beschreven.
  {
    Eigen::Affine3d pose;
    pose = Eigen::Translation3d((xOffset + step * 10), yOffset - step * i, 0.0);// Hierbij word de pen in 10 stappen naar rechts verplaatst en de hoofte blijft hetzelfde doordat de xOffset + step x 10 niet veranderd.
    points.push_back(pose);// Geef de punten mee aan de vector.
  }  
  //Move the tool from the worksurface
  for (unsigned int i = 0; i<1; i++) // De pen wordt van het papier afgehaald
  {
    Eigen::Affine3d pose;
    pose = Eigen::Translation3d((xOffset + step * 10) , (yOffset - step * 10), safeOffset);// De z coordinaat wordt veranderd om de pen van het papier te halen.
    points.push_back(pose);// Geef de punten mee aan de vector.
  } 
  //Move the tool to part 2/2
  for (unsigned int i = 0; i<1; i++)// Beweeg naar het volgende coordinaat in een stap.
  {
    Eigen::Affine3d pose;
    pose = Eigen::Translation3d((xOffset + step * 10), (yOffset - step * 5) , safeOffset);// De hoogte blijft hetzelfde en hij zal in het midden van de bovenste streep komen te staan.
    points.push_back(pose);// Geef de punten mee aan de vector.
  } 
  //Part 2/2
  for (unsigned int i = 0; i < 11; i++)// Dit gedeelte van de T word in 10 stappen beschreven.
  {
    Eigen::Affine3d pose;
    pose = Eigen::Translation3d((xOffset + step * 10) - step * i, (yOffset - step * 5), 0.0);// Hierbij blijft de yOffset hetzelfde en zal de xOffset afnemen van + step x 10 naa
    points.push_back(pose);// Geef de punten mee aan de vector.
  }   
  //Move the tool from the worksurface
  for (unsigned int i = 0; i<1; i++)
  {
    Eigen::Affine3d pose;
    pose = Eigen::Translation3d(xOffset , (yOffset - step * 5), safeOffset);

    Eigen::Matrix3d m;
    m = Eigen::AngleAxisd(0.0, Eigen::Vector3d::UnitX()) * Eigen::AngleAxisd(M_PI, Eigen::Vector3d::UnitY()) * Eigen::AngleAxisd(0.0, Eigen::Vector3d::UnitZ());
    pose.linear() = m;

    points.push_back(pose);// Geef de punten mee aan de vector.
  }   
  return points;
}



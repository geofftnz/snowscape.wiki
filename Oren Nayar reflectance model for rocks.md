http://glslsandbox.com/e#19724.1

rock: http://glslsandbox.com/e#19724.2

    // oren-nayar
		float roughness = 0.5;
		float albedo = 1.0;
		float roughness2 = roughness*roughness;
		float onA = 1.0 - 0.5 * (roughness / (roughness+0.57));
		float onB = 0.45 * (roughness / (roughness+0.09));
		
		float ndotl = dot(nor,light);
		float ndotv = dot(nor,-rd);
		
		float ai = acos(ndotl);
		float ar = acos(ndotv);
		
		float onAlpha = max(ai,ar);
		float onBeta = min(ai,ar);
		float onGamma = dot(-rd - nor * dot(-rd,nor),light - nor * dot(light,nor)); // ?
		
		float dif = (albedo / 3.1415927) * max(0.0,dot(nor,light)) * (onA + (onB * max(0.0,onGamma) * sin(onAlpha) * tan(onBeta)));